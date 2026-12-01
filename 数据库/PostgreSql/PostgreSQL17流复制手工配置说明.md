# PostgreSQL 17 + TimescaleDB 手工配置流复制说明

适用环境

| 项目 | 内容 |
| --- | --- |
| 操作系统 | Windows Server 2019 / 2022 |
| 数据库 | PostgreSQL 17.11-5-windows-x64 |
| 扩展 | timescaledb-postgresql-17-windows-amd64 v2.30.2 |
| 主库 | 192.168.1.101 |
| 备库 | 192.168.1.102（由主库克隆而来） |
| 安装目录 | `D:\PostgreSQL\17\bin` |
| 数据目录 | `D:\PostgreSQL\17\data` |
| 服务名 | `postgresql-x64-17` |
| 端口 | 5432（两台相同，因主机不同不冲突） |
| 复制用户 | `repl_user` |
| 复制槽 | `standby_slot` |
| 复制方式 | 异步物理流复制（单主单备） |

本文全部为手工命令，不依赖任何脚本。命令均在**管理员身份**的 CMD 中执行。

---

## 第 0 章 前置检查

### 0.1 版本必须完全一致

在两台机器分别执行，输出必须相同：

```bat
"D:\PostgreSQL\17\bin\postgres.exe" --version
"D:\PostgreSQL\17\bin\psql.exe" -U postgres -d postgres -c "SELECT extversion FROM pg_extension WHERE extname='timescaledb';"
```

物理复制的数据页格式直接取决于版本，PostgreSQL 大版本或 TimescaleDB 版本不一致都不能建立复制。

### 0.2 克隆虚机必须处理三件事

| 项目 | 处理方式 |
| --- | --- |
| 克隆类型 | 必须是完整克隆。链接克隆共享底层磁盘，两台不能同时运行 |
| 计算机名 | 备库改成独立名称，例如 `pg-standby-102` |
| IP 地址 | 备库改为 `192.168.1.102`，不能与主库相同 |
| Machine SID | 用 `sysprep` 通用化，或使用 NewSID 类工具重新生成 |

修改计算机名和 IP：

```powershell
Rename-Computer -NewName "pg-standby-102" -Restart
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.102 -PrefixLength 24 -DefaultGateway 192.168.1.1
```

### 0.3 网络与时间

```bat
ping 192.168.1.101
ping 192.168.1.102
w32tm /query /status
```

两台机器时间偏差建议控制在 1 分钟内，否则日志和延迟判断会失真。

### 0.4 磁盘空间

备库磁盘至少要能容纳主库完整数据量，并留出 20% 以上余量用于 WAL 和临时文件。

查看主库数据量（在主库执行）：

```sql
SELECT pg_size_pretty(pg_database_size(datname)) AS size, datname
FROM pg_database ORDER BY pg_database_size(datname) DESC;
```

### 0.5 备份现有环境

对两台虚机各打一个 PVE 快照。手工配置过程中任何一步出错都可以直接回滚，这比事后修复快得多。

---

## 第 1 章 主库配置（192.168.1.101）

### 1.1 连接主库

```bat
"D:\PostgreSQL\17\bin\psql.exe" -h 127.0.0.1 -p 5432 -U postgres -d postgres
```

需要输入 postgres 超级用户密码。若不想每次输入，可创建 `%APPDATA%\postgresql\pgpass.conf`：

```text
127.0.0.1:5432:postgres:postgres:你的超级用户密码
```

注意主机必须写 `127.0.0.1`，与连接参数完全一致才匹配。

### 1.2 创建复制用户

```sql
CREATE ROLE repl_user WITH LOGIN REPLICATION PASSWORD '换成你的强密码';
CREATE ROLE repl_user WITH LOGIN REPLICATION PASSWORD 'BI9LSMX54knfQ5uu';
```

密码要求：16 位以上，只使用字母、数字和 `_ . @ -`，避免引号和反斜杠带来的转义问题。

如果用户已存在，改为重置密码：

```sql
ALTER ROLE repl_user WITH LOGIN REPLICATION PASSWORD '换成你的强密码';
```

### 1.3 创建物理复制槽

```sql
SELECT pg_create_physical_replication_slot('standby_slot');
```

确认创建成功：

```sql
SELECT slot_name, slot_type, active FROM pg_replication_slots;
```

复制槽的作用是让主库在备库消费之前不删除对应 WAL。备库长期离线会导致主库 WAL 堆积，所以第 1.4 步必须同时设置保留上限。

### 1.4 修改主库参数

用 psql 执行 `ALTER SYSTEM`，等价于写入 `postgresql.auto.conf`，不需要手工编辑 `postgresql.conf`：

```sql
ALTER SYSTEM SET listen_addresses = 'localhost,192.168.1.101';
ALTER SYSTEM SET wal_level = 'replica';
ALTER SYSTEM SET max_wal_senders = 10;
ALTER SYSTEM SET max_replication_slots = 4;
ALTER SYSTEM SET wal_keep_size = '2GB';
ALTER SYSTEM SET max_slot_wal_keep_size = '20GB';
ALTER SYSTEM SET hot_standby = on;
```

参数说明

| 参数 | 作用 | 生效方式 |
| --- | --- | --- |
| `listen_addresses` | 监听业务网卡，供备库连接 | 重启 |
| `wal_level` | 产生物理备库所需 WAL | 重启 |
| `max_wal_senders` | 允许的 WAL 发送进程数，基础备份也会占用 | 重启 |
| `max_replication_slots` | 允许创建复制槽数量 | 重启 |
| `wal_keep_size` | 额外保留 WAL，应对短期断线 | 重载 |
| `max_slot_wal_keep_size` | 单个复制槽最多保留的 WAL，防止撑满磁盘 | 重载 |
| `hot_standby` | 备库可提供只读查询 | 重启 |

`wal_keep_size` 和 `max_slot_wal_keep_size` 的实际取值要按业务 WAL 产生速率调整。20GB 只是保守起点：如果每日产生 30GB WAL，备库断线一天就会触发上限。

### 1.5 修改 pg_hba.conf

编辑 `D:\PostgreSQL\17\data\pg_hba.conf`，在文件末尾追加一行：

```text
# 允许备库以复制用户建立物理复制连接
host    replication     repl_user       192.168.1.102/32        scram-sha-256
```

要点

- 数据库字段必须写 `replication`，不是具体库名
- 来源地址精确到 `/32`，只允许这一台备库
- 认证方式用 `scram-sha-256`，PG17 默认支持
- 该文件必须放在已有规则之后、且不要插在 `host all all` 之类宽泛规则前面

修改后重载配置，无需重启：

```sql
SELECT pg_reload_conf();
```

### 1.6 配置 Windows 防火墙

只放行来自备库的连接：

```bat
netsh advfirewall firewall add rule name="PostgreSQL-Replication" dir=in action=allow protocol=TCP localport=5432 remoteip=192.168.1.102 profile=any
```

如已存在同名规则，先删除再添加：

```bat
netsh advfirewall firewall delete rule name="PostgreSQL-Replication"
```

### 1.7 重启主库使参数生效

`wal_level`、`listen_addresses`、`hot_standby` 修改后必须重启。请安排在维护窗口。

```bat
net stop postgresql-x64-17
net start postgresql-x64-17
```

### 1.8 验证主库

```sql
SHOW wal_level;
SHOW max_wal_senders;
SHOW listen_addresses;
SELECT slot_name, slot_type, active FROM pg_replication_slots;
```

预期结果：`wal_level = replica`，复制槽存在且 `active = f`（备库还没连上）。

`pg_hba.conf` 中 `replication` 那一行只能在建立复制连接时才会被匹配，普通 psql 登录验证不了它。最直接的验证方式就是第 2.4 步的 `pg_basebackup`：能成功拉完基础备份，说明复制用户、密码、`pg_hba` 和防火墙全部正确。

---

## 第 2 章 备库配置（192.168.1.102）

### 2.1 确认当前状态

克隆过来的备库上，PostgreSQL 服务可能仍在运行，并且数据目录与主库完全一致。这个数据目录**不能直接当备库使用**，原因：

- 缺少 `standby.signal`，启动时不会进入恢复模式
- 缺少 `primary_conninfo`，不知道该连哪个主库
- 两个完全相同的集群同时写入会产生数据冲突

正确做法是重新做一次基础备份。

### 2.2 停止备库服务

```bat
net stop postgresql-x64-17
```

确认端口已释放：

```bat
netstat -ano | findstr :5432
```

没有输出才继续。如果还有进程，用任务管理器结束对应 PID。

### 2.3 备份并移走旧数据目录

不要删除，改名保留，确认成功后再清理：

```bat
move "D:\PostgreSQL\17\data" "D:\PostgreSQL\17\data.cloned_20261130"
```

确认目录已不存在：

```bat
dir "D:\PostgreSQL\17"
```

此时应该只剩 `bin`、`pgAdmin 4` 等目录，没有 `data`。

### 2.4 执行基础备份

```bat
set PGPASSWORD=你的复制用户密码
"D:\PostgreSQL\17\bin\pg_basebackup.exe" -h 192.168.1.101 -p 5432 -U repl_user -D "D:\PostgreSQL\17\data" --format=plain --wal-method=stream --progress --slot=standby_slot --checkpoint=fast
```

参数说明

| 参数 | 作用 |
| --- | --- |
| `-D` | 目标数据目录，必须不存在或为空 |
| `--format=plain` | 直接生成可启动的数据目录，不是压缩包 |
| `--wal-method=stream` | 备份期间同时流式接收 WAL，保证备份一致性 |
| `--progress` | 显示进度 |
| `--slot=standby_slot` | 使用主库上已创建的复制槽 |
| `--checkpoint=fast` | 立即触发检查点，缩短备份开始等待时间 |

执行完成后确认目录完整：

```bat
dir "D:\PostgreSQL\17\data\PG_VERSION"
```

文件必须存在，内容为 `17`。

如果需要加密传输，在主库配置证书后加 `--sslmode=require`。当前内网环境可不加。

### 2.5 创建 standby.signal

这是 PostgreSQL 12 之后标记备库的方式，文件内容为空：

```bat
type nul > "D:\PostgreSQL\17\data\standby.signal"
```

### 2.6 写入复制连接配置

编辑 `D:\PostgreSQL\17\data\postgresql.auto.conf`，在文件末尾追加：

```text
listen_addresses = 'localhost,192.168.1.102'
hot_standby = on
recovery_target_timeline = 'latest'
primary_conninfo = 'host=192.168.1.101 port=5432 user=repl_user password=你的复制用户密码 application_name=standby_102 sslmode=prefer connect_timeout=10'
primary_slot_name = 'standby_slot'
logging_collector = on
log_directory = 'log'
```

说明

- 必须写在 `postgresql.auto.conf`，不要写 `postgresql.conf`，避免以后 `ALTER SYSTEM` 互相覆盖
- 若同名参数已存在，后出现的生效，直接把新的放在文件末尾即可
- `application_name` 会显示在主库 `pg_stat_replication` 里，便于识别
- `recovery_target_timeline = 'latest'` 便于后续主备切换后仍能跟随新时间线

更安全的做法是不在配置文件里写明文密码，改用 pgpass。若服务以 `NT AUTHORITY\NetworkService` 运行，pgpass 路径是：

```text
C:\Windows\ServiceProfiles\NetworkService\AppData\Roaming\postgresql\pgpass.conf
```

内容：

```text
192.168.1.101:5432:replication:repl_user:你的复制用户密码
```

此时 `primary_conninfo` 里去掉 `password=` 部分。

### 2.7 修复数据目录权限

`pg_basebackup` 是以管理员身份运行的，生成的文件默认只有管理员能访问。PostgreSQL 服务通常以 `NT AUTHORITY\NetworkService` 运行，必须显式授权，否则服务启动直接失败。

先确认服务账户：

```bat
sc qc postgresql-x64-17
```

查看 `SERVICE_START_NAME` 一行。然后授权（用 SID 形式，避免中文系统名称差异）：

```bat
icacls "D:\PostgreSQL\17\data" /inheritance:r /grant:r "*S-1-5-32-544:(OI)(CI)F" "*S-1-5-18:(OI)(CI)F" "*S-1-5-20:(OI)(CI)F" /T
```

对应关系

| SID | 账户 |
| --- | --- |
| `S-1-5-32-544` | Administrators |
| `S-1-5-18` | SYSTEM |
| `S-1-5-20` | NETWORK SERVICE |

如果 `SERVICE_START_NAME` 是自定义本地账户（例如 `postgres`），额外授权：

```bat
icacls "D:\PostgreSQL\17\data" /grant:r "postgres:(OI)(CI)F" /T
```

### 2.8 启动备库

```bat
net start postgresql-x64-17
```

如果失败，不要只看 `net start` 的 3534 错误，直接前台启动拿真实报错：

```bat
"D:\PostgreSQL\17\bin\pg_ctl.exe" start -D "D:\PostgreSQL\17\data" -w -t 60
```

控制台打印的第一条 ERROR 就是根因。常见的有：

| 报错关键字 | 原因 | 处理 |
| --- | --- | --- |
| `Permission denied` / `could not open directory` | 数据目录权限不足 | 重做 2.7 |
| `could not create lock file` | 同上 | 同上 |
| `invalid value for parameter` | `postgresql.auto.conf` 有语法错误 | 检查 2.6 每一行 |
| `port 5432 already in use` | 旧实例没停干净 | 查 `netstat -ano` 结束进程 |
| `database files are incompatible` | 版本不一致 | 核对 0.1 |

日志文件位置：`D:\PostgreSQL\17\data\log\`。

### 2.9 验证备库

```bat
"D:\PostgreSQL\17\bin\psql.exe" -h 127.0.0.1 -p 5432 -U postgres -d postgres -c "SELECT pg_is_in_recovery();"
```

必须返回 `t`。若返回 `f`，说明 `standby.signal` 没生效，检查文件是否存在、数据目录是否被启动过。

查看接收与重放位置：

```sql
SELECT pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn() AS replayed,
       now() - pg_last_xact_replay_timestamp() AS replay_delay;
```

无业务写入时 `replay_delay` 为 `NULL` 属正常，不代表复制异常。

---

## 第 3 章 复制状态验证与日常监控

### 3.1 主库侧

```sql
SELECT application_name,
       client_addr,
       state,
       sync_state,
       sent_lsn,
       write_lsn,
       flush_lsn,
       replay_lsn,
       write_lag,
       flush_lag,
       replay_lag
FROM pg_stat_replication;
```

正常结果

| 字段 | 期望值 |
| --- | --- |
| `application_name` | `standby_102` |
| `client_addr` | `192.168.1.102` |
| `state` | `streaming` |
| `sync_state` | `async` |
| `replay_lag` | 通常接近 0，随负载波动 |

若 `state` 为 `startup`、`catchup` 或空，说明备库正在追赶或连接未建立。

### 3.2 复制槽状态

```sql
SELECT slot_name,
       active,
       restart_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;
```

`retained` 持续增大说明备库跟不上或已断线，接近 `max_slot_wal_keep_size` 时主库磁盘会紧张。

### 3.3 建议的告警项

- `pg_stat_replication` 中查不到备库记录
- `replay_lag` 持续超过业务可接受阈值
- 复制槽 `retained` 超过 10GB
- 主库 `pg_wal` 目录体积异常增长

---

## 第 4 章 故障切换与恢复

当前配置是**异步单主单备，没有自动切换**。主库故障时必须人工判断，切勿让两台同时接受写入。

### 4.1 提升备库

确认原主库已经停止或已从网络隔离后，在备库执行：

```bat
"D:\PostgreSQL\17\bin\pg_ctl.exe" promote -D "D:\PostgreSQL\17\data"
```

或：

```sql
SELECT pg_promote();
```

提升后备库转为可读写，`pg_is_in_recovery()` 返回 `f`。

### 4.2 业务切换

修改 MES / SCADA 连接串或 DNS 指向 `192.168.1.102`，并把 5432 端口防火墙策略调整到允许业务网段访问。

### 4.3 原主库重新加入

原主库数据已经落后，不能直接启动当备库。有两种处理方式：

方式一：重建（简单可靠）

```bat
rem 在原主库：停服务、改名旧数据目录
net stop postgresql-x64-17
move "D:\PostgreSQL\17\data" "D:\PostgreSQL\17\data.old"
rem 然后按第 2.4 到 2.8 步，以新主库为目标重新做一次基础备份
```

方式二：pg_rewind（快，但有前提）

前提是原主库开启了 `wal_log_hints = on` 或初始化时启用了数据校验和。否则 `pg_rewind` 会拒绝执行，只能用方式一。

### 4.4 避免脑裂

- 提升前必须确认原主库进程已停止
- 两台机器不要配置同一个浮动 IP 同时对外
- 恢复网络前先确认原主库不会再以主库身份启动

---

## 第 5 章 常见问题

### 5.1 备库启动报 3534 "服务没有报告任何错误"

这是 Windows 服务包装器吞掉了 stderr 的表现，本身不是根因。直接前台启动：

```bat
"D:\PostgreSQL\17\bin\pg_ctl.exe" start -D "D:\PostgreSQL\17\data" -w -t 60
```

### 5.2 psql 报 `fe_sendauth: no password supplied`

本地连接需要密码但没提供。三种解决方式：

1. 连接时去掉 `-w`，让它提示输入
2. 设置环境变量：`set PGPASSWORD=你的密码`
3. 创建 `%APPDATA%\postgresql\pgpass.conf`，格式 `主机:端口:库:用户:密码`

### 5.3 主库日志出现 `no pg_hba.conf entry for replication connection`

`pg_hba.conf` 没加对应行，或加了但没重载。执行 `SELECT pg_reload_conf();`，并确认来源 IP 精确匹配。

### 5.4 备库日志出现 `requested WAL segment has already been removed`

断线时间过长，需要的 WAL 已被清理。只能重新做基础备份。预防措施是合理设置 `wal_keep_size`，并监控复制槽堆积。

### 5.5 备库日志出现 `replication slot ... is active for PID`

主库上还有残留的 walsender 连接。在主库执行：

```sql
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE backend_type = 'walsender';
```

### 5.6 批处理脚本中文乱码

如果使用批处理辅助配置，中文字符需要同时满足：

- 文件保存为 GBK（CP936）编码
- 换行必须为 CRLF，不能用 LF
- 文件开头执行 `chcp 936`

三者任一不满足都会出现乱码或 `'xxx' is not recognized` 这类错位解析错误。纯 ASCII 的脚本不受此限制。

### 5.7 TimescaleDB 相关问题

- 主备必须使用完全相同的 TimescaleDB 版本，否则备库重放时报错并停止
- `shared_preload_libraries` 中必须包含 `timescaledb`，备库由基础备份自动继承
- 不需要为 hypertable 单独配置逻辑复制，物理复制会复制全部 chunk、压缩数据和元数据

---

## 第 6 章 生产注意事项

1. **流复制不是备份**。误删除、误更新会被同步到备库。必须另行配置定期基础备份和 WAL 归档，并定期做恢复演练。

2. **异步复制存在极小数据丢失窗口**。主库提交后立即宕机时，最后少量事务可能未到达备库。若业务要求零丢失，需要改同步复制 `synchronous_commit = on` 并配置 `synchronous_standby_names`，代价是主库提交延迟受备库影响。

3. **复制槽必须配上限**。`max_slot_wal_keep_size` 是保护主库磁盘的最后一道闸门，宁可让复制槽失效后重建备库，也不要让主库磁盘写满。

4. **人工切换需演练**。提升、改连接、恢复原主库的完整流程应至少演练一次，并记录每一步耗时和判断依据。

5. **建议补充监控**。至少覆盖：备库连接状态、重放延迟、复制槽堆积量、`pg_wal` 目录体积、磁盘剩余空间。

6. **配置变更记录**。每次调整 `wal_keep_size`、`max_slot_wal_keep_size` 都应记录原因和数值依据，避免后人无从判断。

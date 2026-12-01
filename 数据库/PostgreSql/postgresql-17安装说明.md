# 安装出现Unable to initialize installer

PostgreSQL 17 开始**彻底弃用了旧的 VBS 脚本**，改用 PowerShell 脚本（`initcluster.ps1`）来初始化数据库集群。Windows Server 2019 默认的 PowerShell 执行策略是 **"AllSigned"**（只允许运行签名脚本），而 EDB 官方安装包的脚本**没有数字签名**，导致安装程序直接初始化失败。

## 解决方案
临时修改 PowerShell 执行策略

1. 以**管理员身份**打开 PowerShell

2. 执行以下命令查看当前执行策略：

   ```
Get-ExecutionPolicy -List
   ```

   如果看到 `MachinePolicy` 或 `LocalMachine` 是 `AllSigned` 或 `Restricted`，就是这个问题。

3. 临时修改为允许未签名脚本运行：

   ```
   Set-ExecutionPolicy Bypass -Scope LocalMachine -Force
   ```
   
4. **重新运行 PostgreSQL 安装程序**（仍然以管理员身份）
   
5. 安装完成后，**恢复安全的执行策略**：

   ```
   Set-ExecutionPolicy RemoteSigned -Scope LocalMachine -Force
   ```


# Locale 选择

Chinese (Simplified), China

# 安装后配置

## 添加访问授权

打开 `D:\pgdata\17\pg_hba.conf`，在文件末尾添加：

```
# 允许局域网所有主机使用密码认证连接
host    all             all             192.168.1.0/24            scram-sha-256
```

⚠️ **注意**：PostgreSQL 17 默认使用 `scram-sha-256` 认证，不要用旧的 `md5`，否则会连接失败。

## 修改字符集

编辑D:\PostgreSQL\17\data\postgresql.conf

将Chinese (Simplified)_China.936修改为：Chinese (Simplified)_China.utf8
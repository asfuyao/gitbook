# 更新timescaledb

1. 解压缩安装包
2. 停止调用pgsql的程序
3. 停止pgsql服务

```shell
net stop postgresql-x64-17
```

3. 进入timescaledb安装目录运行setup.exe
4. 输入配置文件全路径

``````
D:\PostgreSQL\17\data\postgresql.conf
``````

5. 启动pgsql服务

```shell
net start postgresql-x64-17
```

6. 升级扩展

```shell
psql.exe -X -U postgres -d 数据库名 -c "ALTER EXTENSION timescaledb UPDATE TO '2.30.2';"
```

如果出现这类错误：无法加载库 "D:/PostgreSQL/17/lib/timescaledb-tsl-2.30.2.dll": The specified procedure could not be found.，应该是PostgreSQL的小版本过低，例如：17.10只兼容到timescaledb2.29.2，需要升级PostgreSQL到17.11


# Makefile

```python
# Makefile 是一个用来自动化构建和编译项目的配置文件。它配合 make 工具（一个在 Unix/Linux 系统上广泛存在的命令行工具）一起工作。
# Makefile 中的每一行都是一个命令，make 工具会按照顺序执行这些命令。
# Makefile 可以用来执行各种任务，比如编译代码、运行测试、打包项目等。类似于前端工程的 npm run <scripts>，但更强大和灵活。

.PHONY: dev migrate upgrade init-db
# 启动指令：make dev...

# 启动开发服务器
dev:
	poetry run uvicorn src.main:app --reload --port 8000 --host 127.0.0.1

# 生成 Alembic 迁移脚本
# 设置默认的提交信息，如果命令行没传，就默认用 "auto_migration"
msg ?= auto_migration

migrate:
	poetry run alembic revision --autogenerate -m "$(msg)"
# 传入自定义参数
#		make migrate msg="add_user_table"
# 如果不传参数，则会使用默认的 "auto_migration"
#		make migrate

# 升级数据库到本地迁移历史记录的 head 最新版本
upgrade:
	poetry run alembic upgrade head

# 降级数据库到本地迁移历史记录的 base 初始版本
init-db:
	poetry run alembic upgrade base
```


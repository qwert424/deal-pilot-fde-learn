# Agent Server 商业授权问题

官方 Agent Server 的生产自部署需要 License Key；本地开发与生产部署的授权要区分。参见[官方自部署文档](https://docs.langchain.com/langsmith/deploy-standalone-server)。

[Aegra](https://github.com/aegra/aegra) 是采用 Apache-2.0 许可证的社区替代服务，提供兼容 LangGraph SDK 的接口，可以自行部署，不需要 LangChain 的商业授权。

下面使用 uv 创建一个独立工程，启动 Aegra。

## 初始化工程

```shell
uvx --python 3.12 --from aegra-cli aegra init aegra-demo --template 1 --name aegra-demo
cd aegra-demo
uv sync --python 3.12
```

## 启动服务

在 `aegra-demo` 根目录执行：

```bash
uv run aegra dev --host 127.0.0.1 --port 2026
```

该命令自动启动 PostgreSQL 容器、初始化数据库，并在本机启动支持代码热更新的 Aegra 服务。首次运行需要下载数据库镜像。

看到 `Application startup complete` 后，打开 [API 文档](http://127.0.0.1:2026/docs)。能显示接口列表，说明服务已经启动。保持这个终端运行。


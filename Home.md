# sqlseed Wiki

**从已有表结构出发，为 SQLite 和 PostgreSQL 生成测试数据。**

sqlseed 提供离线 Python API，也可以通过命令行、Web 工作台或 MCP 工具使用。AI 是可选辅助，用于建议或修复生成规则。

## 第一次使用

| 我想做什么 | 从这里开始 |
| --- | --- |
| 在 Python 中生成第一批数据 | [快速上手 / Getting Started](https://github.com/sunbos/sqlseed/wiki/Getting-Started) |
| 在浏览器中连接数据库、编辑规则和预览 | [Web 工作台指南](https://sunbos.github.io/sqlseed/web-workbench/) |
| 在终端中生成、检查或重放数据 | [CLI 参考](https://sunbos.github.io/sqlseed/guide/#cli-reference) |
| 查找安装与使用中的常见问题 | [常见问题 / FAQ](https://github.com/sunbos/sqlseed/wiki/FAQ) |
| 查完整参数、生成器、AI 或 MCP 配置 | [文档导航 / Documentation](https://github.com/sunbos/sqlseed/wiki/Documentation) |

需要 **Python 3.10+**。按使用方式选择安装包，无需安装全部组件。仅使用浏览器工作台时：

```bash
python -m pip install sqlseed-web
sqlseed-web
```

打开 [http://127.0.0.1:8630](http://127.0.0.1:8630)。命令随安装包提供，不需要仓库源码或自定义启动脚本。

准备好数据库和表后，可以手动配置、预览并生成数据；这些功能不要求安装 AI。Python 完整建库示例见[中文 README](https://github.com/sunbos/sqlseed/blob/main/README.zh-CN.md#快速开始)。

## 文档如何分工

- **README**：项目简介、安装选择和能直接运行的第一个示例。
- **Wiki**：入门导航与常见问题。
- **[正式文档](https://sunbos.github.io/sqlseed/)**：完整用法、参数、支持范围和维护规则，与源码一起审查和更新。
- **[Releases](https://github.com/sunbos/sqlseed/releases)**：已发布版本和变更记录。

完整参考集中维护在正式文档中。Wiki 的简短示例与说明不能代替数据库支持范围或版本迁移说明。

## English

sqlseed generates test data for existing SQLite and PostgreSQL tables. Use the offline Python API, CLI, Web workbench, or MCP tools; AI assistance is optional.

Start with the [English README](https://github.com/sunbos/sqlseed#quick-start) or the [User Guide](https://sunbos.github.io/sqlseed/guide/). This Wiki provides a lightweight entry point and FAQ; complete references are maintained with the source in the documentation site.

## 反馈问题

请在 [GitHub Issues](https://github.com/sunbos/sqlseed/issues) 提供包版本、最小表结构、生成配置和完整错误信息；不要贴数据库密码、API key 或真实敏感数据。贡献代码与文档前，请阅读 [CONTRIBUTING.md](https://github.com/sunbos/sqlseed/blob/main/CONTRIBUTING.md)。

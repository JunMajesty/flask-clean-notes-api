# flask-clean-notes-api

基于真实开源项目 [`chonhan/flask_restapi_clean_architecture`](https://github.com/chonhan/flask_restapi_clean_architecture) 的 fork 改造，用于展示后端工程能力：读懂源码、定位问题、做可验证的改进、编写集成测试、生成文档与压测数据。

- 上游作者：chonhan
- 上游许可证：MIT（见 `LICENSE`）
- 本仓库保留上游 MIT 许可与版权声明
- 上游的架构与接口形态归功于原作者

## 真实改造点

上游是 Flask 干净架构练习，依赖 Pipenv 与多模块配置，本地端到端运行和测试成本较高。

具体改动：取其资源化 API 思路，提供零配置 SQLite 应用、分页、集成测试与压测；干净架构分层归功于原作者。

## 本地运行与复现

见各框架标准启动方式。验证命令：

```bash
python -m pytest tests/ --cov=app --cov-report=term-missing -q
python scripts/benchmark.py
```

## 说明

测试与压测数字均来自本机真实运行，保存在 `docs/` 下；不同环境会有差异。

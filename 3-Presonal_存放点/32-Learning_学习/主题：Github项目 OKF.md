
# 仓库
> https://github.com/open-knowledge-format
## 有什么
### ① 点文件夹
- `.agents/`、`.claude-plugin/`、`.antigravity-plugin/` — 插件分发配置
### ② 示例与指南
- **`bundles/`** — 四套成品知识包，点开看目录
	- `ga4/` — GA4 电商数据
	- `stackoverflow/` — 问答数据与表关系
	- `crypto_bitcoin/` — 区块与交易
	- `acme_retail/` — 零售指标与可认证计算
- `connectors/` — 外部系统集成指南
- `samples/` — 前三套示例的生成配方，不是成品
### ③ 实现方式
- **`skills/`** — 让助手按规范读写知识包
	- `okf-generate/` — 写入、迁移、校验；附字段表和模板
	- `okf-consume/` — 读取、扫描、按来源回答；附信任规则
- `src/` — Python 参考实现，点开看结构
	- `reference_agent/`
		- `cli.py`、`runner.py` — 命令入口与运行流程
		- `bundle/`、`viewer/` — 文档与索引处理、可视化
		- `sources/`、`web/`、`tools/`、`prompts/` — 数据来源、网页读取、工具与提示词
- `tests/`、`pyproject.toml` — 自动化测试与 Python 项目配置
### ④ 其他根目录文件与隐藏目录
- `LICENSE.md`、`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md` — 许可与协作
- `.gitignore` — Git 忽略规则
- `README.md`、**`SPEC.md`** — 项目介绍与 OKF v0.3 格式规范
## 是什么
### ① 规则：OKF 是什么
- `README.md`：项目介绍、用途与使用入口。
- `SPEC.md`：格式规范，规定元数据、来源、信任、路径等语义。
### ② 技能：让助手按规则读写
`skills` 内有两个技能：
- **okf-generate**：编写、更新、迁移、校验知识包；附字段表、模板、迁移指南和校验脚本。
- **okf-consume**：读取知识包、回答问题并说明证据；附信任规则和扫描脚本。
### ③ 示例：写出来长什么样
- `bundles`：四套已写好的示例知识包——GA4、Stack Overflow、Bitcoin、Acme Retail，含文档和可视化结果。
- `samples`：前三套示例的生成配方，包括来源网址和复现命令。
- 区别是：**bundles 看成品，samples 看怎么生成成品。**
### ④ 实现：自动化工具怎么做
- `src/reference_agent`：Python 参考代理，包括命令行、生成流程、文档与索引处理、网页获取、提示词和可视化器。它是一种示范实现，不是 OKF 格式本身。
- `connectors`：外部系统集成指南；此快照中是 Google Cloud Knowledge Catalog。
- `tests`：自动化测试。
- `pyproject.toml`：Python 项目的依赖和入口定义。
- 此外还有许可证、贡献规则，以及不同代理宿主的插件分发配置；保存这些文件不等于全部安装或启用。
# 资料
## 主要参考内容
- 包/示例与demo
- 技能/中文化
	- 
- 说明/中文化
	- `README.md`：项目介绍、用途与使用入口。
	- `SPEC.md`：格式规范，规定元数据、来源、信任、路径等语义。
## 捆绑包demo
- 描述description：覆盖什么、什么时候用
- 区别wiki：脚注单向链接
- 结构/type非空：保留名与概念
## okf-generate
## okf-consume
## README
## SPEC


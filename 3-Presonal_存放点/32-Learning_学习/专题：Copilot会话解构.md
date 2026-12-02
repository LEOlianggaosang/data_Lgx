#vscode/copilot
# copilot解析过程
- `vscode-ui` 技能：用于把回答里的结构化信息显示成 VS Code 原生组件
	- 支持对比表、指标卡、柱状图、提示标签和可展开的说明
	- 外观会适配 VS Code 主题，只负责聊天内容的展示
- 构架图
	- "skill":"html-preview"
	- .github\\instructions\\mermaid.instructions.md
		- .vscode\\extensions\\mermaidchart.vscode-mermaid-chart-2.8.4\\package.json"
	- Use computer - computer-use (MCP Server)
		- "code":"var windows = cua.listWindows()
# 共性与差异
## 特性
- 拖动上下文、复制图片
- ask与plan模式，explain代理
- 自定义智能体与模块化
- 自动审批/自动评估反馈方式/自动选择模型
- 工作树与子代理
- 会话回退与分支
## 回复
1. 提示
	- 引导
	- 制定计划
	- 提供选项
2. 思考过程 <- 图标
	- 思考/推理
	- 调用/工具/技能...
		- 阅读
		- 读取：Reviewed
			- 新建
			- 修改
				- 以补丁生效
			- 删除
		- 命令行
		- 脚本
	- 搜索
		- 提取网页URL
		- 查询文件更改状态：Inspected
	- 子智能体委派
3. 完成步骤
4. 汇报
# 废料与缓存
> 旧聊天会话归档与清理
> 会话定位登记的想法非常蠢，不如记录我自己的想法延伸
- 代码分析：工作区代码理解尝试
- 项目分析：工作区库理解尝试
- 内容总结：先行解读内容
- 知识补充：依赖库
	- `git submodule`：适用于“主项目依赖另一个独立项目”，例如主项目引用公共组件库
	- `git subtree`：想把 B 放到 A 的某个子目录中，同时保留历史，更适合使用 
- ~~自我解释：解释会话过程提及内与会话新功能~~
- ~~知识补充：会话记录~~
	- 上下文压缩/提示词？
	- 记录方式：表层行为/调试日志？
	- 思考过程/工具调用/使用脚本
	- 提问-补充/思考-步骤/执行-动作/回复-建议
- ~~能力拓展：推送卡片~~
- ~~内容总结：分析推送~~

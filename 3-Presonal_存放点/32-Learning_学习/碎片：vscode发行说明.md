#vscode/官网
# 共性
## agent-host：主要更新项目
- 代理主机协议（AHP）从多个VS Code窗口连接同一个代理会话
	- 可选项：`智能体类型选择`？
- [VS Code 代理主机架构](https://code.visualstudio.com/docs/agents/concepts/agent-host)
	- vscode官网文档/agent（在开始下面）/概念/代理主机架构
- [引入Agent Host，用于持久且可移植的代理会话](https://code.visualstudio.com/blogs/2026/08/26/agent-host-architecture)
	- 发行说明中引出
## copilot：主要更新方向
- Aagent视图
- Chat视图
## 阶段总结 1.144
1. 代理主机（Agent Host）
2. AHP 代理主机协议
3. Copilot harness
4. 代理窗口
5. Copilot Fusion
6. Copilot订阅+CC/CX
7. Canvas自定义界面
8. 自动化
9. 生图
10. md编辑
***
# Visual Studio Code 1.149更新
[Visual Studio Code 1.149](https://code.visualstudio.com/updates/v1_149)
一个更快、更强大的编辑器，成为你所有工作流程的核心。本周，选择使用更平滑的滚动和更快、更轻的语法高亮功能，并直接在 VS Code 中预览 PDF。当需要审查时，通过代理安全审查发现隐藏的秘密
- 编辑器
	- 编辑器性能：尝试使用 GPU 加速渲染，使用 WebAssembly 实现更平滑的滚动和更快的语法高亮。
- 代理视图
	- git凭据复用
	- 聊天视图跳转代理视图
	- 右侧边更改页面
		- 审核更改：选择一个不同的基础分支来比较代理人的工作。
		- 分离测试文件
	- **多会话排列**，快捷键
- 聊天视图
	- 模型路由器：无需编写 YAML 即可创建并管理模型路由器。
	- 通过安全审查检测密钥（预览版）秘密检测：用 .捕获非结构化凭据，比如密码。/security-review
	- 实时聊天响应统计数据（实验性）
- 编辑体验
	- PDF 预览：在 VS Code 中直接打开 PDF 文档，支持文本搜索、大纲导航、缩放和源代码控制中的并排差异功能。
# Visual Studio Code 1.148更新
[Visual Studio Code 1.148](https://code.visualstudio.com/updates/v1_148)
即使你暂时离开，也能让代理人的工作持续进行。本周，聊天回复开始得更快，活跃的客服人员可以让房东保持清醒。给任务一个独立的开发容器，从旧工作树中回收磁盘空间，无需切换窗口。
- 代理视图
	- 代理聊天性能：减少等待代理主机聊天响应开始的时间。线束迁移到 Agent Host 的过程
	- 让代理继续运行（预览版）：在代理工作时防止系统在受支持主机上出现空闲睡眠。
	- **收件箱导航与组织**（实验性）：收件箱模式按需要关注的内容对代理窗口会话进行分组
- 远程代理
	- 重新设计的远程环境编辑器
	- 排查远程连接问题
	- 工作树清理：从远程主机上的非活动代理工作树中回收磁盘空间。
	- 创建开发容器（实验性）：为代理提供一个独立的 Linux 工作区，无需编写容器配置。
	- 沙箱配置文件（实验性）：为每个远程代理主机定制沙箱规则，并配备可重用配置文件。
# Visual Studio Code 1.147更新
[Visual Studio Code 1.147](https://code.visualstudio.com/updates/v1_147)
- 稍后发送（实验性）
- 默认浏览器控制集成（预览版）
- 草稿请求（实验性）：在代理窗口中保留多个未发送请求及其上下文和配置，随时准备发送。
- 自定义辅助权限：安全操作与需批准操作
- 可视化聊天响应：代理窗口内联HTML 视觉效果。
- 用于不同任务偏好模型路由器（实验型）
# Visual Studio Code 1.146更新
[Visual Studio Code 1.146](https://code.visualstudio.com/updates/v1_146)
- 收件箱模式
	- 设置开启
	- 会话列表分组选择
	- ***改变会话分类方式：维度从“项目”换成“注意力”***
- 计划移除 “本地” 框架，专门使用 “copilot” 框架
	- 本地转为企业化/类cb？
- 编辑器视图聊天：单独窗口
- 智能体视图：拓展市场
# Visual Studio Code 1.145更新
[Visual Studio Code 1.145](https://code.visualstudio.com/updates/v1_145)
# Visual Studio Code 1.144更新
[Visual Studio Code 1.144](https://code.visualstudio.com/updates/v1_144)
- 云端
- CF
- GPT Image 2.5 Flare 生图
- 智能体自定义：增加画布
	- 上下文打开
- 管理工作树存储
- 在代理窗口中启用扩展
- 连接器
- 用斜杠指令管理副驾驶的自定义
- 会话管理优化
	- 聊天移动
	- 嵌套会话
	- 无工作区
	- 会话组自定义图标和颜色
- 语音
# Visual Studio Code 1.143更新
[Visual Studio Code 1.143](https://code.visualstudio.com/updates/v1_143)
- 发行亮点：此版本使 Copilot 成为新会话的默认使用工具，并增加了比较模型、回收存储、本地运行模型及文件变更导航的工具。
- 1默认/1预览/3实验
# Visual Studio Code 1.142更新
[Visual Studio Code 1.142](https://code.visualstudio.com/updates/v1_142)
# Visual Studio Code 1.141更新
[Visual Studio Code 1.141](https://code.visualstudio.com/updates/v1_141)
# Visual Studio Code 1.140更新
[Visual Studio Code 1.140](https://code.visualstudio.com/updates/v1_140)
# Visual Studio Code 1.139更新
[Visual Studio Code 1.139](https://code.visualstudio.com/updates/v1_139)
# Visual Studio Code 1.138更新
[Visual Studio Code 1.138](https://code.visualstudio.com/updates/v1_138)
# Visual Studio Code 1.137更新
[Visual Studio Code 1.137](https://code.visualstudio.com/updates/v1_137)
# Visual Studio Code 1.136更新
[Visual Studio Code 1.136](https://code.visualstudio.com/updates/v1_136)
# Visual Studio Code 1.135更新
[Visual Studio Code 1.135](https://code.visualstudio.com/updates/v1_135)
此版本帮助您继续跨应用的代理会话，获得对代理工作的第二意见，并在更简化的代理窗口中理解聊天使用情况。
1. 在VS Code中继续外部代理会话
2. Rubber Duck（实验版）
3. 代理窗口用户体验改进
4. 详细聊天使用情况
## Aagent
- 其他应用中创建的最近 Copilot 或 Claude 代理会话
	- 设置：`chat.agentSessions.showExternal`
- Rubber Duck：模型互相挑刺发现盲区
	- 指令：`/rubber-duck`
- 单窗格布局/经典布局？编辑器标题区域差异、视图模式、代码审查和附件的操作
	- 设置：`sessions.layout.singlePaneDetailPanel`
- 简化的会话控制与信息：标题下拉菜单/多聊天标签页
	- Pill可以显示变更、拉取请求、问题、代理交互的对象
	- 右键选择可见性
## Chat
- 置顶聊天滚动
	- 设置：`chat.stickyScroll.enabled` 几分之几形式显示 / `chat.experimental.stickyScroll.enabled` 气泡形式显示
- 聊天回复页脚
	- 悬停：完成时间/使用模型/输入输出缓存/额度使用
- 沙箱技术？
# Visual Studio Code 1.134更新
[Visual Studio Code 1.134](https://code.visualstudio.com/updates/v1_134)
该版本帮助您跨窗口协作，并排整理相关聊天，并更快地导航长对话。
1. 并排聊天
2. 提示时间线
3. 在聊天中查找
4. 预览HTML文件
## Aagent
- 侧聊：保持相关对话的可见性。把聊天或分代理聊天拖到一个群里
	- 选中内容转发：实时答疑
	- 思考过程拖动子代理：并列查看

# Visual Studio Code 1.133更新
[Visual Studio Code 1.133](https://code.visualstudio.com/updates/v1_133)

# Visual Studio Code 1.132更新
[Visual Studio Code 1.133](https://code.visualstudio.com/updates/v1_133)

# Visual Studio Code 1.131更新
[Visual Studio Code 1.131](https://code.visualstudio.com/updates/v1_131)

# Visual Studio Code 1.130更新
[Visual Studio Code 1.130](https://code.visualstudio.com/updates/v1_130)

# Visual Studio Code 1.129更新
[Visual Studio Code 1.129](https://code.visualstudio.com/updates/v1_129)

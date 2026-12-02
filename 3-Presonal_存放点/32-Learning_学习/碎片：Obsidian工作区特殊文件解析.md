#Obsidian
# 格式
> 单元格式模版

## 文件归属
> 什么文件类型
### 文件名
> 特性
#### 段落
> 嵌套形式
#### 元素
> 属性与内容
#### 格式
> 代码单元格式
# 内容
> 正文
## 核心
> json
### workspace
> 实时应用界面记忆布局，不同步
> 记忆布局用于复原关闭后下次打开的界面

#### 段落
- 主界面（分页）"main"
	- 分屏 切分容器 子成员
		- 标签 切分容器 子成员
			- 节点 叶子容器 状态
				- 笔记 md文件 状态
		- 排列/数量
	- 垂直/水平分屏
- 左侧边 "left"
	- 分屏 垂直分屏 子成员
		- 标签 分栏 子成员
			- 节点 叶子容器 状态
				- 插件提供 分栏 状态
		- 排列/数量
	- 垂直分割
	- 宽度
	- 收起
- 右侧边 "right"
	- 一般放指向分栏，其余与左侧边界面一致
- 左导航 "left-ribbon"
	- "hiddenItems" 组件注入后的隐藏情况
- 新窗口 "floating"
	- 浮窗 "floating" 子成员
		- 窗口 "window" 子成员
			- 标签 除侧边栏外，与主界面一致
		- 垂直/水平分屏
		- 坐标、宽度/高度、最大化 "maximize"、缩放"zoom"
- 活跃历史 "active"
	- "lastOpenFiles"：打开的/有历史的/某标签页/记录
#### 元素
- "type": 
	- 容器类
		- "split" 树枝分叉：页面区域切割，嵌套对象
		- "tabs" 标签页：一个带选项卡的标签页
		- "leaf" 树叶：终端节点标志，承接实际内容物，容器/对象类
	- 对象类
		- "markdown" 文件：具体笔记或附件格式存在于标签页
			- 记录关于文件渲染的属性，设置相关，"更多“选项中相关
		- 分栏
			- "file-explorer" "lucide-folder-closed" "文件列表"
			- "search" "lucide-search"  "搜索"
			- "bookmarks" "lucide-bookmark" "书签"
			- "tag" "lucide-tags" "标签"
			- "all-properties" "lucide-archive" "添加笔记属性"
			- "calendar" "calendar-with-checkmark" "calendar"
		- 指向分栏
			- "outline" "lucide-list" "大纲"
			- "footnotes" "lucide-file-signature" "脚注"
			- "file-properties" "lucide-info" "笔记属性"
			- "backlink" "links-coming-in" "反向链接"
			- "outgoing-link" "links-going-out" "出链"
- "state": 
	- 只有包含的文件本身 "leaf"/"state"
	- 文件视图渲染属性/更多 "markdown"/"state"
		- 文件相对路径 "file"
		- 阅读/编辑模式 "mode": "preview"/"source"
		- 源码/预览视图 "source": false
		- 视图中显示反向链接选项 "backlinks": true
		- 底部反向链接视图选项："backlinkOpts": {}
			- 折叠搜索结果 "collapseAll":false
			- 展开额外上下文 "extraContext": false
			- 排序选项 "sortOrder": "alphabetical"
			- 显示搜索选项 "showSearch": false
			- 搜索项 "searchQuery": 
			- 反链/链接当前文件/列表折叠 "backlinkCollapsed": false
			- 潜链/提到当前文件/列表折叠"unlinkedCollapsed": true
	- **分栏属性...**
#### 格式
- 变量，值，结构，单元，成员
- 单元
	- 归属区域段落（左导航、聚焦页、活跃历史除外）
		- id "id"
		- 类型 "type"
		- 成员
			- 容器类 "children" 
			- 对象类 "state"
		- **其他**...
- 分屏 "split"
	- 容器类 "children"
		- 并列数组
	- 定位/主视图专用 "direction": "horizontal"，"vertical"
	- 宽度/侧边栏专用 "width" 具体数值
	- 是否收起//侧边栏专用 "collapsed"
- 浮动 "floating"
	- 容器类 "children"
		- 并列数组
- 新窗口 "window"
	- 容器类 "children"
		- 并列数组
	- 垂直/水平分屏
	- 坐标 "x" "y"
	- 宽度/高度 "width" "height"
	- 最大化 "maximize"
	- 缩放 "zoom"
- 标签页 "tabs"
	- 分割线/侧边栏专用 "dimension" 具体数值
	- 容器类 "children"
		- 并列数组
	- 排列/数量
- 节点 "leaf"
	- 对象类 "state"
	- 单页
- 文件 "markdown"
	- 对象类 "state"
		- 指向文件 "file"
		- **文件属性**...
	- 文件容器/图标 "icon": "lucide-file"
	- 悬浮文字/标题 "title"
- 分栏 分栏名
	- 对象类 "state"
		- 指向分栏
		- **分栏属性**...
	- 文件容器/图标 "icon"
	- 悬浮文字/标题 "title"
- 导航 "hiddenItems"
	- "switcher:打开快速切换": false
	- "daily-notes:打开/创建今天的日记": false
	- "graph:查看关系图谱": false
	- "templates:插入模板": false
	- "quickadd:QuickAdd": false
	- "command-palette:打开命令面板": false
	- "canvas:新建白板": false
	- "bases:新建数据库": false
	- "zk-prefixer:创建时间戳笔记": false
	- "workspaces:管理工作区布局": false
	- "random-note:开始漫游笔记": false
### graph
> 关系图谱自定义设置记录，同步
#### 元素
### hotkeys
> 快捷键设置记录，同步
> 取消的默认设定要写出来并置空

#### 格式
- 名称/归属设定 “前缀归属”
	- 视快捷键提供者而定
- 附加键 "modifiers"
	- "Alt"
	- "Mod"
	- "Shift"
- 有效物理按键名 "key"
	- 字母
	- 数字
	- 符号
	- FN
### bookmarks
> 书签收藏页面设置记录，同步

#### 段落
- 内容物
	- 嵌套组：group
		- 内容物
	- 嵌套物：file

#### 元素
- 组 group
	- items 内容物
- 文件 file
	- path
		1. 实际笔记路径
	- subpath（可选）
		1. 实际章节
		2. 实际块
- 搜索页 search
	- query
		1. 搜索输入的内容
#### 格式
- 类型 type
- ID ctime
- 内容（类型差异）
- 别称（可选） title
## 插件
> json
### data
> calendar 记录设置

## 数据库
> 非json
### base
> base文件的本质
#### 段落
#### 元素
#### 格式
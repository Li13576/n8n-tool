# n8n-tool

仓库内容

### 1. `Chat with Postgresql Database.json`

这个工作流的作用是：

- 接收聊天消息
- 让 AI 理解用户想查什么数据
- 自动查看数据库里的表和字段
- 生成 SQL 查询
- 从 PostgreSQL 里取数并返回结果

它适合的场景：

- 用自然语言查询数据库
- 快速做简单数据分析
- 不想每次都手写 SQL

这个工作流里大致包含下面几个部分：

- `When chat message received`
  负责接收聊天输入
- `AI Agent`
  负责理解问题，并决定调用什么工具
- `Get DB Schema and Tables List`
  先查看数据库里有哪些表
- `Get Table Definition`
  查看某张表有哪些字段、字段类型是什么
- `Execute SQL Query`
  真正执行 SQL
- `OpenAI Chat Model`
  提供大语言模型能力
- `Chat History`
  保存对话上下文

### 2. `Agent with custom HTTP Request.json`

这个工作流的作用是：

- 接收聊天输入
- 让 AI 调用自定义 HTTP 工具去抓网页
- 提取网页正文
- 去掉多余标签
- 转成 Markdown
- 把网页内容返回给 AI 或用户

它适合的场景：

- 抓取网页正文
- 让 AI 读取网页内容后再回答问题
- 做简单的网页信息获取工具

这个工作流里大致包含下面几个部分：

- `On new manual Chat Message`
  负责手动聊天触发
- `ReAct AI Agent`
  负责思考并调用工具
- `HTTP_Request_Tool`
  把“抓网页”包装成 AI 可调用的工具
- `HTTP Request`
  真正发起网页请求
- `Exctract HTML Body`
  提取 HTML 的 body 内容
- `Remove extra tags`
  去掉脚本、样式等无关内容
- `Convert to Markdown`
  把 HTML 转成更好读的 Markdown
- `Send Page Content`
  输出最终页面内容

## 如何导入到 n8n

1. 打开 n8n。
2. 选择导入工作流。
3. 上传这个仓库里的 `.json` 文件。
4. 导入后，检查每个节点的凭据和参数。
5. 补上你自己的数据库连接或 API 配置。

## 使用前要注意

### PostgreSQL 工作流

你需要先准备好：

- PostgreSQL 数据库连接
- n8n 中对应的 Postgres credentials
- OpenAI 模型凭据

为什么要检查这些：

- JSON 里保存的是工作流结构
- 但真正能不能跑起来，还取决于你的账号、密码、连接地址这些配置

### HTTP 工作流

你需要先准备好：

- OpenAI 模型凭据
- 可访问的网页 URL

还要注意：

- 某些网站可能会限制抓取
- 页面太长时，返回内容可能会被截断
- 如果网页结构很复杂，提取出来的正文可能需要再调整

## 建议的仓库结构

```text
n8n-tool/
├── README.md
├── Chat with Postgresql Database.json
└── Agent with custom HTTP Request.json
```


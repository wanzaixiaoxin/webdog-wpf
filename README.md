# WebDog

**WebDog** 是一款基于 WPF (.NET 9) 的现代化 HTTP 和 WebSocket 客户端调试工具，功能类似于 Postman / Insomnia，提供完整的请求构建、响应查看、环境变量、主题切换等特性。

## 功能特性

### HTTP 请求
- 支持方法：`GET` `POST` `PUT` `DELETE` `PATCH` `HEAD` `OPTIONS`
- 请求参数：Query、Headers、Body 均支持启用/禁用切换
- Body 类型：`none` `JSON` `Text` `Form Data` `URL-encoded` `Raw` `Binary`
- JSON 格式化和语法校验
- 语言选择器自动设置 Content-Type（JSON / XML / HTML / Text / JavaScript）
- 文件上传（multipart/form-data）
- 二进制文件拾取

### 认证支持
- **无认证** / **Bearer Token** / **Basic Auth**
- **API Key**（支持 Header 或 Query 参数位置）
- **OAuth 2.0**（Client Credentials 授权模式）

### 响应查看
- **Pretty** - 语法高亮视图（JSON / XML / HTML）
- **Raw** - 纯文本视图
- **Tree** - JSON 树形结构浏览
- **Preview** - HTML 渲染预览（WebBrowser），图片内联显示
- 响应内容搜索（匹配计数）
- 状态码彩色标识（2xx 绿 / 3xx 黄 / 4xx5xx 红）
- 详细信息：响应时间、大小、Content-Type、Headers、Cookies

### 请求耗时分析
- DNS 解析 / TCP 连接 / TLS 握手 / TTFB / 传输 / 总耗时（毫秒）

### WebSocket 客户端
- 连接 WS / WSS 端点
- 支持自定义子协议和请求头
- 收发文本和二进制消息

### 导出
- **cURL** 命令
- **代码片段**：C# (HttpClient)、Python (requests)、JavaScript (fetch)
- 复制响应正文
- 保存响应到文件

### 环境变量
- 键值对变量管理
- `{{variable}}` 语法自动替换（URL / Headers / Body / 认证字段）
- 持久化存储

### 界面
- 深色/浅色主题一键切换
- 自定义窗口标题栏（WindowChrome + 最小化/最大化/关闭按钮）
- 行号编辑器（`LineNumberTextBox`）
- 换行切换
- 批量编辑对话框

### 请求历史
- 自动保存最近 200 条请求记录
- 搜索和删除
- 重新加载历史请求

## 技术栈

| 组件 | 技术 |
|------|------|
| 框架 | WPF (.NET 9) |
| 语言 | C# 12 |
| HTTP | `SocketsHttpHandler` + 自定义 `ConnectCallback` |
| WebSocket | `ClientWebSocket` |
| 序列化 | `System.Text.Json` |
| 日志 | 文件日志 (`logs/webdog.log`) |
| 外部依赖 | **无**（零外部 NuGet 包） |

## 快速开始

### 环境要求

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Windows 10 / 11

### 构建和运行

```powershell
# 使用构建脚本
.\build.bat

# 或手动构建
dotnet restore
dotnet build
```

构建产物位于 `WebDog\bin\Debug\net9.0-windows\WebDog.exe`。

## 项目结构

```
WebDog/
├── App.xaml / App.xaml.cs          # 应用入口 + 全局异常处理
├── MainWindow.xaml / .cs           # 主窗口 UI + 代码后置
├── Assets/
│   └── WebDog.ico                  # 应用程序图标
├── Controls/
│   └── LineNumberTextBox.cs        # 行号编辑器控件
├── Converters/
│   └── Converters.cs               # 值转换器集合
├── Models/
│   ├── EnvVariable.cs              # 环境变量模型
│   ├── FormParamModel.cs           # Form 参数（支持文件上传）
│   ├── HistoryItem.cs              # 历史记录条目
│   ├── JsonNodeModel.cs            # JSON 树节点
│   ├── KeyValuePair.cs             # 通用键值对模型
│   ├── RequestConfig.cs            # 请求配置 + 认证配置
│   ├── ResponseData.cs             # 响应数据 + 耗时 + Cookie
│   └── WsMessage.cs                # WebSocket 消息模型
├── Services/
│   ├── CodeSnippetService.cs       # 代码片段生成
│   ├── CurlService.cs              # cURL 命令生成
│   ├── HttpService.cs              # HTTP 客户端核心
│   ├── Logger.cs                   # 文件日志
│   ├── OAuthService.cs             # OAuth 2.0 令牌获取
│   ├── StorageService.cs           # 持久化存储
│   ├── SyntaxHighlighter.cs        # 语法高亮引擎
│   ├── ThemeService.cs             # 主题切换
│   └── WsService.cs                # WebSocket 客户端
├── Themes/
│   ├── DarkTheme.xaml              # 深色主题资源
│   ├── LightTheme.xaml             # 浅色主题资源
│   └── Shadows.xaml                # 窗口阴影效果
└── ViewModels/
    ├── MainViewModel.cs            # 主视图模型
    ├── RelayCommand.cs             # ICommand 实现
    └── ViewModelBase.cs            # INotifyPropertyChanged 基类
```

## 许可证

MIT

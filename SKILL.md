---
name: "chatgpt-search"
description: "使用 ChatGPT 浏览器搜索网页内容。当用户要求用 ChatGPT/ChatGPT 搜索信息时触发。支持：1) 打开 ChatGPT 网页；2) 输入搜索词并执行搜索；3) 提取搜索结果返回给用户。"
---

# ChatGPT Search Skill

通过 ChatGPT 浏览器界面搜索网页内容的工作流。

## 前置条件

- Chrome 浏览器已开启并允许调试（chrome://inspect/#remote-debugging）
- OpenClaw gateway 已重启（npx 符号链接修复后）
- 用户已登录 ChatGPT 账号

## 工作流

### 1. 打开 ChatGPT

使用 `browser` 工具打开 chat.openai.com：

```
browser(action="open", profile="user", url="https://chat.openai.com")
```

### 2. 等待页面加载

获取页面快照确认加载完成：

```
browser(action="snapshot", targetId="<返回的targetId>")
```

### 3. 点击搜索框并输入

定位输入框（通常 ref 包含 `1_34` 或类似的 textbox），点击后输入搜索词：

```
browser(action="act", request={"kind": "click", "ref": "<输入框ref>"}, targetId="<targetId>")
browser(action="act", request={"kind": "type", "ref": "<输入框ref>", "text": "<搜索词>"}, targetId="<targetId>")
```

### 4. 提交搜索

按回车键执行搜索：

```
browser(action="act", request={"kind": "press", "key": "Enter"}, targetId="<targetId>")
```

### 5. 等待结果

等待 ChatGPT 生成回复，期间可多次 snapshot 查看进度。看到 "停止流式传输" 按钮消失表示完成。

### 6. 提取结果

获取最终快照，从 statictext 元素中提取 ChatGPT 的回复内容。

## 注意事项

- 如果遇到 `No snapshot found` 错误，重新执行 `snapshot` 获取当前页面状态
- 如果页面已有关于 ChatGPT 的聊天记录，新搜索会创建新对话
- 结果提取时认准 `heading "ChatGPT 说："` 之后的 `statictext` 内容
- 每次搜索前确保有一个干净的输入框可用（可以刷新页面重新开始）

## 错误处理

| 错误 | 解决方案 |
|------|----------|
| `spawn npx ENOENT` | 执行 `sudo ln -s /opt/homebrew/opt/node@22/bin/npx /usr/local/bin/npx` 后重启 gateway |
| `Chrome MCP attach failed` | 确保 Chrome 开启调试模式，用户在浏览器中允许连接 |
| `timed out` | 重启 OpenClaw gateway 后重试 |
| `No snapshot found` | 重新执行 snapshot 获取最新页面状态 |

# dsh-paperclip

DSH Web GUI 回形针按钮插件：在输入框右侧添加一个 📎 按钮，点击选择文件（支持拖拽），文件内容自动插入到输入框，方便把代码/文本直接发给 agent。

A single 📎 paperclip button in the DSH web GUI composer: click to pick files (or drag & drop), file contents are inserted into the textarea so you can hand code/text to the agent directly.

## 兼容性

需要 DSH `^0.4.0-rc.2`（v0.2.7 起 `engines.dsh`、`peerDependencies`、`dshWorkshop.compatibility` 统一对齐 `0.4.0-rc.2`；`@deepseek-ai/dsh-client-runtime` 已从 DSH 移除，客户端上下文类型改用 `@deepseek-ai/cordis` 的 `Context`，React peer 放宽到 `^18.2.0 || ^19.0.0`）。

## 功能 Features

- 📎 输入框右侧回形针按钮，一键选择文件
- 🖱️ 支持拖拽文件到输入框
- 📄 支持常见文本/代码格式（HTML、JS、TS、CSS、JSON、MD、Python 等 30+ 扩展名）
- 🔤 多文件批量上传（最多 10 个，单个 ≤ 5MB）
- 🌐 中英文双语（zh / en）
- 🧩 零服务端依赖，纯浏览器端实现

## 安装 Install

```bash
dsh plugin --profile web add dsh-paperclip
```

或者手动安装（本仓库）：

```bash
dsh plugin --profile web add ./dsh-paperclip
```

## 使用 Usage

1. 刷新 Web GUI 页面
2. 点击输入框右侧的 📎 按钮选择文件，或直接把文件拖进输入框
3. 文件内容会以代码块格式插入输入框：

```
📄 index.html (1.2 KB)
```html
<!DOCTYPE html>
...
```
```

4. 发送消息，agent 即可读取文件内容

## 开发 Development

```bash
npm install
npm run build    # 构建 lib/（tsdown）
npm run watch    # 监听模式
```

## 反馈 / Feedback

有问题、建议或想新增文件格式？欢迎提 issue：

- 🐛 **Bug 反馈**：描述问题 + 复现步骤
- 💡 **功能建议**：告诉我们你想加什么功能或格式支持
- 💬 **一般讨论**：任何关于回形针插件的反馈都欢迎

👉 [提交 Issue](https://github.com/zmm863-commits/dsh-paperclip/issues/new)

📧 联系邮箱：25894126@qq.com

---

## 许可证 License

MIT

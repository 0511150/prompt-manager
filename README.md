# Prompt 私人工作台

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/0511150/prompt-manager)

**给常用的 Prompt 找个家，用的时候少翻聊天记录。**

好用的提示词收藏了一堆，散在聊天记录、笔记和各种文档里，真要用时又找不到。找到之后，还得把里面的人名、语气、需求挨个改一遍。

这个小工具就是干这件事的：把 Prompt 整理好，填几个变量，复制出去用。部署在自己的 Cloudflare 账号里，电脑和手机打开网页就能访问同一份工作区。

[部署自己的工作台](#怎么部署) · [使用与维护说明](docs/GUIDE.md) · [反馈问题](https://github.com/0511150/prompt-manager/issues)

## 先看它怎么用

### 一份模板，换着用

正文里写 `@@变量名@@`，上方就会出现对应输入框。比如把邮件的收件人、语气、需求填好，预览会跟着变，点「复制文字」就能拿走替换好的全文。

![实际操作：填写模板变量、预览并复制结果](demo/template.gif)

常用的几组值可以存进「组合库」，下次一键填入。同一个文件夹里的 Prompt 共用组合，换模板也不用重新填那几项资料。

### 像整理文件一样整理 Prompt

左侧用文件夹分类，文件和文件夹都能拖动排序；上面是文档标签和收藏栏。写邮件、审代码、学东西，各放各的位置，常用的随手点开。

![实际操作：浏览文件夹、切换文档和搜索](demo/organize.gif)

### 文字和参考图，放在一起

支持 Markdown、代码块和 LaTeX，编辑、预览、左右对照都能切。截图可以直接粘贴或拖进来，也能选择本机图片；需要用时，再分别复制文字和图片，或者把原图打包下载。

![实际操作：添加参考图、预览和查看图片](demo/images.gif)

## 日常用起来还有这些

- **自动保存**：默认停手 10 秒保存并解锁，时间可以自己调。
- **跨设备用**：数据存在自己的 Cloudflare 账号里。同一篇同时打开时有编辑保护，避免两边互相覆盖。
- **断网留草稿**：编辑中的内容会留在当前浏览器，联网后检查版本再同步。
- **改错了能找回**：默认保留 20 条工作区历史，可以调整，也可以下载备份到本机。
- **自己的密码门禁**：没有注册流程，一份私人工作区，用部署时设置的密码登录。

它负责整理和复用 Prompt，**不内置 AI 对话，也不需要填模型 API Key**。复制结果后，去你常用的 AI 工具里用就行。

## 怎么部署

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/0511150/prompt-manager)

1. 准备一个 Cloudflare 账号，先开通 R2。
2. 点上面的按钮，按页面提示部署。
3. 在 Secret `ACCESS_PASSWORD` 里设置网站密码，至少 12 个字符。
4. 部署完成，打开网站，用这个密码登录。

不用准备 VPS。应用使用 Workers、R2 和 Durable Objects；具体费用以你账号的套餐和实际用量为准。

更新已有实例时，继续用原来的 Worker 和存储，保留原密钥及 `AccessControl` 数据。详细部署、旧版更新、备份恢复和本机开发步骤放在 [使用与维护说明](docs/GUIDE.md)。

## 关于数据

工作区和图片加密保存在自己的 R2 里，备份下载到本机。服务端能解密数据，所以请部署在自己掌控的账号下。更多细节见 [安全说明](SECURITY.md)。

动图录自本机运行的真实项目，使用示例内容。

用着顺手的话，欢迎给个 Star。遇到不好用的地方，也欢迎 [提个 Issue](https://github.com/0511150/prompt-manager/issues)。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/0511150/prompt-manager)


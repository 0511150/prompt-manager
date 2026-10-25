# 开源：给常用 Prompt 找个家，部署在自己的 CF 上

不知道大家有没有这个情况：好用的提示词收藏了一堆，散在聊天记录、笔记和文档里。真要用的时候找半天，找到之后还得把人名、语气、需求重新改一遍。

所以折腾了个 **Prompt 私人工作台**，把常用 Prompt 放在一起，按文件夹整理，用的时候填变量、复制走。

GitHub：https://github.com/0511150/prompt-manager

### 先看动图

比如写邮件，不用每次改整段提示词。正文里写好 `@@收件人@@`、`@@语气@@` 这样的变量，打开模板填一下，预览跟着变，点「复制文字」就能拿去用了。

![填写变量、预览并复制结果](https://raw.githubusercontent.com/0511150/prompt-manager/main/demo/template.gif)

经常用的几组资料还能存进「组合库」，下次一键填入。同一个文件夹里的 Prompt 共用这些组合。

整理方式也很直接：左边是文件夹，可以拖动归类和排序；上面有标签页和收藏栏。写邮件、审代码、学东西，分开放，找起来方便点。

![浏览文件夹、切换文档和搜索](https://raw.githubusercontent.com/0511150/prompt-manager/main/demo/organize.gif)

如果 Prompt 还要配参考图，截图可以粘贴、拖入，也可以从本机选。文字和图片放在一起，之后分别复制，或者把原图打包下载。

![添加参考图、预览和查看图片](https://raw.githubusercontent.com/0511150/prompt-manager/main/demo/images.gif)

以上都是本机运行项目录的，里面是示例内容。

### 目前能干什么

- 文件夹、拖动排序、收藏、搜索、多标签。
- Markdown 编辑和预览，支持代码块、LaTeX，也能左右对照。
- 模板填变量，保存常用变量组合，复制替换好的全文。
- 图片附件、原图下载、ZIP 打包。
- 自动保存，断网保留本地草稿，跨设备访问同一份内容。
- 默认保留 20 条历史，改错可以恢复，也能下载备份。

它就是个存放和复用 Prompt 的工具，没有内置 AI 对话，不用配置模型 API。复制完去自己常用的 AI 里用。

### 怎么部署

跑在 Cloudflare Workers + R2 + Durable Objects 上，不用另外买 VPS。

仓库里有 **Deploy to Cloudflare** 按钮。先开通 R2，点按钮，在 `ACCESS_PASSWORD` 填一个至少 12 位的网站密码，部署完就能登录了。费用看自己账号的套餐和用量。

只有一份私人工作区，没有注册那一套。工作区和图片加密存在自己的 R2，服务端能解密，请部署在自己掌控的账号里。

项目地址：https://github.com/0511150/prompt-manager

欢迎大家试试，有哪里用着别扭可以提 Issue。觉得有用的话，求个 Star，也欢迎聊聊你平时怎么收纳 Prompt。

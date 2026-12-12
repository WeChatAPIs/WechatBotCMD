> [!TIP]
> **📢 推广｜把 ChatGPT / AI 机器人接进企业微信：以员工账号身份在外部群和客户私聊里自动回复**
>
> 官方群机器人只能往内部群推送，进不了客户所在的外部群；想让 AI 读到客户消息，还得先开通会话存档。如果你想把类似本项目的 AI 聊天机器人用在企业微信的客户服务和社群运营上，可以看看 [WeChatAPI Labs 企业微信 API 接口服务](https://wechatapilabs.com/zh/wecom/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd)：
>
> - **[企业微信外部群机器人](https://wechatapilabs.com/zh/solutions/wecom-external-group-bot/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd)**：以员工账号身份在客户外部群里读取群聊、@ 成员并自动回复
> - **[企业微信智能客服](https://wechatapilabs.com/zh/solutions/customer-service/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd)**：AI 自动回复常见问题，复杂问题转人工，始终以原员工身份回复客户
> - **[ChatGPT 接入微信与企业微信教程](https://wechatapilabs.com/zh/solutions/ai-bot/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd)**：大模型接入的整体架构和 Python 示例代码
> - **[会话与聊天历史接口](https://wechatapilabs.com/zh/docs/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd#history-private)**：拉取单聊和群聊历史，**无需开通会话存档**
> - **私有化部署**：部署在企业自己的服务器或云账号里，消息数据不经过第三方服务器
>
> 📖 [企业微信 API 接口文档](https://wechatapilabs.com/zh/docs/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd) ｜ 🤖 [OpenClaw 接入企业微信教程](https://wechatapilabs.com/zh/solutions/openclaw-wecom/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd) ｜ 💬 [免费试用 / 联系我们](https://wechatapilabs.com/zh/contact/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd)
>
> <sub>以上为推广内容，由 [WeChatAPI Labs](https://wechatapilabs.com/zh/?utm_source=wechatapis&utm_medium=github&utm_campaign=wechatbotcmd) 提供，与本项目无关，以下为项目原文。</sub>

---


## 🌍 *[English](README-en.md) ∙ [简体中文](README.md)*

# 微信机器人-WechatBotCMD 🤖

微信机器人WechatBotCMD是一个创新的基于Python 3.11开发的项目，通过结合ChatGPT模型和微信原生API，为用户提供智能聊天、自动绘画、自动发朋友圈、自动发视频号等多样的API集成服务，旨在提升日常沟通效率和趣味性。包括但不限于：以高情商回复心仪的女生、制作头像、AI绘画、通过文字完成多个API处理（如获取天气、根据天气生成图片并自动发布到朋友圈等功能）。

<details><summary><font color="#FF0000" size="5">免责声明【必读】</font></summary>

本工具仅供学习和技术研究使用，不得用于任何商业或非法行为，否则后果自负。

本工具的作者不对本工具的安全性、完整性、可靠性、有效性、正确性或适用性做任何明示或暗示的保证，也不对本工具的使用或滥用造成的任何直接或间接的损失、责任、索赔、要求或诉讼承担任何责任。

本工具的作者保留随时修改、更新、删除或终止本工具的权利，无需事先通知或承担任何义务。

本工具的使用者应遵守相关法律法规，尊重微信的版权和隐私，不得侵犯微信或其他第三方的合法权益，不得从事任何违法或不道德的行为。

本工具的使用者在下载、安装、运行或使用本工具时，即表示已阅读并同意本免责声明。如有异议，请立即停止使用本工具，并删除所有相关文件。

</details>

## 特色功能 ✨
- **聊天画图**：结合ChatGPT模型的高级聊天和绘图能力，提供丰富的交互体验。
- **上下文记忆**：自动记忆与用户的对话上下文，如果10分钟内无回复，则忘记上下文。
- **对话历史限制**：最多记忆10条对话历史，确保交互的连贯性。
- **自动通过好友、自动拉群**
- **视频号视频下载**
- **自动发朋友圈、自动点赞**
- **直播间自动发弹幕**
- **视频号自动回复等**
- **微信防撤回（撤回消息回调）**
- **发送语音条**
- **语音转文字**

## 去水印机器在这里 
- **✨求Star✨** [全网最强去水印机器人](https://github.com/WeChatAPIs/WeChat-Video-Dewartermark)
- 支持视频号、抖音、快手、小红书、微博等各大自媒体平台

## 系统要求 💻

- **Windows操作系统** 或 **Windows云服务器**

- **Python 3.11**

## 安装 🔧

### 启动程序

1. 打开cmd，并进入 `wechatSDK` 目录，运行 `python -m venv venv`创建一个虚拟环境，并运行命令： `venv/Scripts/activate` 来开启虚拟环境。
2. 继续运行 `pip install -r requirements.txt` 将在该python虚拟环境中安装所有依赖。
3. 复制 `env_wechat_back.json` 文件并将其重命名为 `env_wechat.json`，然后修改文件内容(记得去除掉【|】以前的中文和空格，完整格式参考`env_wechat_example.json`)。
4. 运行 `python app.py` 启动程序。

## 常问问题

- **JSON中的值如何填写**
  - 通过postman调用api填写json中最外层的wxid
  - 启动程序后，等待消息回调，在群内、给好友发信息接收到回调信息后填充json中其他值信息
- **ChatGPT并没有支持GPTs的API，你是如何做的**
  - 有些提供openai中转服务的厂商，他们通过破解openai的API，提供了GPTs的API服务，api价格比官方还便宜
- **我不懂技术，如何才能跑起来项目**
  - 如果完全不懂，有点难，可以找身边人协助噢~

## 如何贡献 🤝

欢迎通过Pull Requests来贡献代码。请确保您的代码符合项目的编码标准并通过所有测试。

## 效果展示 🖼️

![img_1_base.png](img%2Fimg_1_base.png)
![img_1_img.png](img%2Fimg_1_img.png)
![img_2_base.png](img%2Fimg_2_base.png)
![img_2_img.png](img%2Fimg_2_img.png)
![img_chat_base.png](img%2Fimg_chat_base.png)
![img.png](img%2Fimg.png)

## 许可证 📄

该项目根据MIT许可证授权。

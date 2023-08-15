# 🌍支持的AI语言模型一览：
- OpenAI GPT-3模型（原生支持）
- OpenAI GPT-3.5模型（原生支持）
- OpenAI GPT-4模型（原生支持）
- ChatGPT网页版 GPT-3.5模型（免费，原生支持）
- ChatGPT网页版 GPT-4模型（需订阅Plus账户，原生支持）
- Bing（免费，原生支持）
- Claude模型（免费，由[LLMs插件](https://github.com/Soulter/LLMS)支持）
- HuggingChat模型（免费，由[LLMs插件](https://github.com/Soulter/LLMS)支持）
- Google Bard（免费，由[LLMs插件](https://github.com/Soulter/LLMS)支持）


# 获取并填写

## 1. OpenAI系

> 至少需要：
> 1. 一个OpenAI账号
> 2. 一个稳定的国外梯子
> 3. 一个清醒、聪明的大脑

**如果您有OpenAI API Key**，可以在`QQChannelChatGPT/configs/config.yaml`下约86行处找到：
```yaml
openai:
  key: 
    - 这里填写你的apikey
    - 这里填写你的apikey，支持多个key，如果只有一个就把这一行删了
  api_base: none
  # 这里是GPT配置，语言模型默认使用gpt-3.5-turbo
  chatGPTConfigs:
    model: gpt-3.5-turbo
    max_tokens: 3000
    temperature: 0.9
    top_p: 1
    frequency_penalty: 0
    presence_penalty: 0
    
  total_tokens_limit: 5000
```

**如果您没有OpenAI API Key**，可以在[此处](https://chat.openai.com/api/auth/session)获得您OpenAI账号下的`session_token`，找到session_token那一段，然后复制双引号内的内容：
<img width="1277" alt="image" src="https://github.com/Soulter/QQChannelChatGPT/assets/37870767/4d11196c-0426-4ba5-8933-a5984df9a3a0">

然后，在`QQChannelChatGPT/configs/config.yaml`下约132行处找到：
```
# 支持使用access_token登录
rev_ChatGPT:
  enable: true
  account:
    - access_token: 这里填写你刚刚复制的access_token。
    - access_token: 这里填写你刚刚复制的access_token，支持多个，如果只有一个就把这一行删了
```

## 2. Claude、HuggingChat、Bard

> 对于Claude，需要美国或者英国的梯子；对于HuggingChat，需要梯子；对于Bard，需要梯子

> 对于上述三种语言模型，都需要一个清醒的大脑

在聊天区内对机器人发送`plugin i https://github.com/Soulter/LLMS`来安装LLMs插件，安装完成之后，发送`llm`查看细节。

如何获取 Claude、Bard 的Cookie？ / 如何注册HuggingChat？ 
1. Claude：https://github.com/KoushikNavuluri/Claude-API
2. HuggingChat：https://github.com/Soulter/hugging-chat-api
3. Bard：https://github.com/acheong08/Bard
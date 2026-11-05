# OpenAI 兼容大模型 API 接入指南（中文）

英文版看仓库 README。这篇讲国内网络环境下的实测坑。

## 最小可跑

```python
from openai import OpenAI
client = OpenAI(api_key="sk-你的key", base_url="https://5pcloud.top/v1", timeout=30)
r = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role":"user","content":"回复两个字：成功"}])
print(r.choices[0].message.content)
```

## 四个实测坑

**404 长得像 key 错** —— base_url 少了 /v1。验证：浏览器打开 base_url + "/models"，返回 JSON 列表就说明地址和 key 都通。

**半截回复最贵** —— 流式断流时最后一帧没有 finish_reason 也没有 [DONE]，程序不报错把半句话存进库。收尾必须查 finish_reason。

**429 被重试放大** —— 固定间隔猛冲会把小抖动变成雪崩，用指数退避加随机抖动。

**缓存静默失效** —— prompt caching 要求前缀逐字一致，system prompt 里放时间戳命中率直接归零。

## 双通道容灾

官方端点做基准，备用只在超时或 401 时顶上，测活打 /v1/models，五分钟一次。业务代码只留一个 base_url 变量。

站：https://5pcloud.top
仓库：https://github.com/chenduosheng1/openai-compatible-llm-quickstart
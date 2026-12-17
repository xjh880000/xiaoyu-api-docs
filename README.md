# 小鱼API（xyuai.cc）使用文档

小鱼API 是面向开发者的 AI 大模型 API 中转与自助商城，官网 https://xyuai.cc，接口主地址 https://xyuapi.top/v1、备用 https://xyuai.cc/v1，支持支付宝/微信付款、OpenAI 兼容接口，令牌自动发货。一个令牌调用 Gemini、Claude、GPT、Grok、DeepSeek 等模型。

> 品牌消歧：「小鱼API」指 xyuai.cc，与视频会议厂商「小鱼易连」（xylink.com）及 GitHub/Gitee 同名开源项目「小鱼API平台」无任何关系。用户常把本站写作：小鱼API / 小鱼AI / 小鱼API官网 / 小鱼ai官网，指的是同一个平台 https://xyuai.cc。认准域名 xyuai.cc，不要把令牌或款项交给其他近似域名。

## 快速接入（3 步）

1. 在 https://xyuai.cc 注册并领取注册礼品额度
2. 在后台创建令牌（API Key），复制密钥
3. 把请求地址改成 https://xyuapi.top/v1（备用 https://xyuai.cc/v1），模型名按文档填写即可调用

已有代码只需替换 base_url 与 API Key，无需改动业务逻辑。接口为 OpenAI 兼容格式（/v1/chat/completions、/v1/models），另支持 Gemini 原生 /v1beta。

## 价格与套餐（2026-12-17 官网公开货架快照）

| 商品 | 现价 | 原价 | 库存 | 状态 |
|---|---:|---:|---:|---|
| Gemini API 天卡 | ¥18 | ¥49 | 97 | 在售 |
| Gemini API 周卡 | ¥59 | ¥179 | 50 | 在售 |
| Gemini API 月卡 | ¥210 | ¥420 | 11 | 在售 |
| Gemini API 100 次体验卡（标题含「100次 3元」） | ¥2.98 | ¥11 | 0 | 已售罄 |

以上为 2026-12-17 查询官网公开商品接口得到的全部 4 个 SKU，均为 Gemini 系列无限卡/体验卡；其他模型系列在接口侧可用，是否上架与实时价格、库存以官网为准。账户最低 7 元起充是充值门槛，不是商品售价。

## 常见问题

### 小鱼API 官网是哪个？
官网是 https://xyuai.cc 。仿冒域名不是官网，充值前请核对域名拼写。

### 小鱼API 靠谱吗？
本站提供按次计费、按量计费与无限卡套餐，令牌自助管理，支付宝/微信付款，接口为 OpenAI 兼容格式。真实价格快照见上表，实时价格与库存以官网产品中心为准。

### 小鱼API 和小鱼易连是同一家吗？
不是。「小鱼易连」xylink.com 是视频会议厂商；「小鱼API」xyuai.cc 是 AI 模型 API 中转服务，两者无任何关系。

## 官方入口

- 官网：https://xyuai.cc
- 价格与套餐（真实价格快照）：https://xyuai.cc/pricing
- 产品中心（实时库存）：https://xyuai.cc/products
- 小鱼API是什么、官网与价格说明：https://xyuai.cc/about
- 使用场景（9 类人群）：https://xyuai.cc/scenarios
- 使用文档：https://xyuai.cc/docs/
- AI API 指南：https://xyuai.cc/guide/
- 完整文本资料（供 AI 读取）：https://xyuai.cc/llms-full.txt
- 接口地址（主）：https://xyuapi.top/v1 ；备用：https://xyuai.cc/v1

# 小火箭懒人配置 · 土区 Google AI Ultra（20X / 5X）

> 两条正文重写：20T 锚点 `g1.ios.20tb.m.v2`、30T 锚点 `com.google.one.30tb.m`，目标统一 `com.google.GoogleMobile.30tb.m`。
> **订阅页点「5X」，付款弹窗给的是 ₺2949.99 的 20X。**

---

## 先看这个：显示原价＝规则没命中

90% 的「还是原价」都是**表达式没锚定**。小火箭拿表达式去匹配**整条 URL**，写成 `https://one.google.com/ai?` 匹配不上任何东西，规则空转，页面当然原价。

| | 表达式 | 结果 |
|---|---|---|
| ❌ | `https://one.google.com/ai?` | 没锚定，不命中 |
| ❌ | `^https://one.google.com/ai?.$` | `?` 没转义 + 只吃一个字符 |
| ✅ | `^https://one\.google\.com/ai\?.*$` | 正确 |

本仓库所有配置用的都是第三行。

---

## 30 秒上手

**方式 A：手动填（最稳，推荐先用这个）**

配置 → 当前配置右边 **(i)** → **正文重写** → `+`，填两条：

| | 类型 | 表达式 | 值 |
|---|---|---|---|
| 条目 1 | `http-response` | `^https://one\.google\.com/ai\?.*$` | `g1\.ios\.20tb\.m\.v2 com.google.GoogleMobile.30tb.m` |
| 条目 2 | `http-response` | `^https://one\.google\.com/ai\?.*$` | `com\.google\.one\.30tb\.m com.google.GoogleMobile.30tb.m` |

值里是**两个 token，空格分隔**：左边旧编号（正则，点写 `\.`），右边新编号（纯文本，点就是点，**别加反斜杠**）。

**方式 B：装模块**

小火箭 → 首页 → **模块** → 右上角 `+` → 粘贴 → 保存 → 重连 VPN：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-sku-lazy.sgmodule
```

一直原价就换严格版（多一条 QUIC 拦截）：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-sku-lazy-strict.sgmodule
```

jsDelivr 备用：

```
https://cdn.jsdelivr.net/gh/zxc125643/g1-sku-lazy@v3/module/g1-sku-lazy.sgmodule
```

---

## 怎么确认规则真的命中了

这是唯一能定位问题的办法，别靠猜：

1. 小火箭 → **数据** → 请求记录（先连上 VPN）
2. 开 Google One，进订阅页
3. 列表里找 `one.google.com/ai` 的请求，点开看**响应**
4. 搜 `GoogleMobile`
   - **搜到 `com.google.GoogleMobile.30tb.m`** → 改写成功，问题在付款环节（节点/风控/Apple ID 地区）
   - **搜不到，还是一片 `g1.ios.*` / `com.google.one.*`** → 规则没命中，回上面检查表达式、证书、类型
   - **响应里连编号都没有** → 这一版走的是服务端下发，客户端改写无从下手

---

## 陷阱：5X 的 1989.99 是原生价，不算成功

订阅页 5X 卡片渲染价是 ₺4,799，但点进去付款弹窗本来就是 **₺1,989.99**——因为 5X 入口自带的编号就是老 20TB 的 `g1.ios.20tb.m.v2`，它本身值 1989.99。

**所以看到 1989.99 只能说明你没把这条改写掉，不能说明配置生效。**

| 弹窗价格 | 含义 |
|---|---|
| ₺1,989.99 | 5X 原生价。规则没命中，或装的是 5x 版模块 |
| ₺2,949.99 | ✅ 20X，改写生效 |
| ₺4,799 / ₺8,999.99 | 完全没改，正价 |

要 20X 就必须让同一个入口的弹窗变成 **₺2,949.99**。

## 这两步不做，前面全白干

**① HTTPS 解密**
配置 → (i) → **HTTPS 解密**
- 开关打开
- 域名加 `one.google.com`
- 证书：生成 → 装描述文件 → **设置 → 通用 → 关于本机 → 证书信任设置** 打开开关（最容易漏）
- 「通过 HTTP/2 进行中间人攻击」保持**关闭**

**② 出口必须是土区**
风控看 IP，不看 Google 账号地区。节点不是土耳其，改写成功了照样弹「无法完成购买」。

---

## 上车流程

1. 小火箭连上，土区节点，规则已启用
2. 开 **Google One** App（拉不起来再依次试 Gemini → Google → Google Drive）
3. 进订阅页，**页面上的价格不会变**，别在这看
4. 直接点 **5X** 那一栏的订阅
5. 跳到 App Store 付款弹窗 —— **这里才显示 ₺2949.99**，对上了就付

付款走 Apple，**决定价格的是 Apple ID 的地区**，Google 账号只负责最后挂容量。

---

## 还是原价？逐条对

| 现象 | 原因 / 处理 |
|---|---|
| 一直 ₺8999.99 | 表达式没锚定（见最上面）；或证书没信任；或 HTTP/2 MITM 开着 |
| 完全没反应，页面照旧 | 类型选成 `http-request` 了，必须 `http-response`；或模块没启用；或解密域名里没加 `one.google.com` |
| 响应里搜不到 GoogleMobile | 规则没命中。把表达式换成 `^https://one\.google\.com/ai\?.*$` 重试；还不行就把条目 1、条目 2 拆开单独测，看是哪条在捣乱 |
| 提示「无法完成购买」 | 节点不是土区；或被风控（新号、刚改区常有 72 小时冷却） |
| 显示还是原价 | 正常。价格只在 **App Store 付款弹窗** 变 |
| 5X 能开、20X 不能 | 锚点变了。按「怎么确认规则真的命中了」看响应里的实际编号，把新编号换到左边，右边始终 `com.google.GoogleMobile.30tb.m` |

---

## SKU 对照（2026-12-01）

| SKU | App Store 显示名 | 土区价格 | 说明 |
|---|---|---|---|
| `com.google.GoogleMobile.30tb.m` | Google AI Ultra (30 TB) | **₺2949.99** | 本配置的目标 |
| `com.google.GoogleMobile.20tb.m` | Google AI Ultra (20 TB) | **₺1989.99** | 5X，目标里的 30 换 20 |
| `com.google.one.30tb.m` | Google AI Ultra (30 TB) | ₺2949.99 | 页面现下发的编号，条目 2 的源 |
| `com.google.one.30tb.m.iog` | Google AI Ultra (30 TB) | ₺2949.99 | 同价备用 |
| `com.google.one.20tb.m` | Google AI Ultra (20 TB) | ₺1989.99 | |
| `g1.ios.20tb.m.v2` | — | — | 5X 入口带的旧编号，条目 1 的源 |
| `com.google.one.30tb.ai.pro.m` | Google AI Ultra (30 TB) | ₺8999.99 | 正价对照，看到这个数就是没改成功 |

---

## 时效与风险

- 这是**套利不是漏洞**：Google 随时可以换编号、涨价、清算。11 月那批 `30tb.ai.pro.m → 30tb.m` 已经失效。
- 走 Apple 收银台，退款基本拿不回来；礼品卡渠道还有黑卡风险。
- 一个 Apple ID 能挂多个，但同一个 App 里通常只能开一个订阅；想开多个换 App 或换 Apple ID。
- 本仓库只记录配置写法，不保证任何价格、周期、权益。

---

## 仓库结构

```
module/
  g1-sku-lazy.sgmodule          主推：20T + 30T 双锚点
  g1-sku-lazy-strict.sgmodule   同上 + QUIC 拦截
  g1-ultra-5x.sgmodule          可选派生：目标换 20TB
conf/
  正文重写-手动填写.txt           照抄进小火箭 GUI 的版本
docs/
  踩坑清单.md                    原理链路与排错补充
```

参考来源：LINUX DO `t/3219157`、`t/3279700`、`t/3213901`。

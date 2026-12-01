# 小火箭懒人配置 · 土区 Google AI Ultra（20X / 5X）

> 配置内容＝ 20T 锚点 + 30T 锚点 两条替换，统一指向 `com.google.GoogleMobile.30tb.m`。
> **订阅页点「5X」，付款弹窗给的是 ₺2949.99 的 20X。**

---

## 30 秒上手（装模块，最省事）

小火箭 → 首页 → **模块** → 右上角 `+` → 粘贴下面这条 → 保存 → 回首页重连一次 VPN：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-sku-lazy.sgmodule
```

一直 ₺8999 拉不起来，换严格版（多一条 QUIC 拦截）：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-sku-lazy-strict.sgmodule
```

GitHub 直链被墙时走 jsDelivr（内容一致）：

```
https://cdn.jsdelivr.net/gh/zxc125643/g1-sku-lazy@v2/module/g1-sku-lazy.sgmodule
```

**模块只管改写，证书还得自己装**（下面「这两步不做前面全白干」）。装上模块后价格还是原价、弹窗也不变，就别在模块上耗了，直接用手动版——手动版就是原始写法，一定生效。

---

## 手动版（不装模块，照截图那样填）

配置 → 当前配置右边 **(i)** → **正文重写** → `+`，填**两条**：

**条目 1（20T 锚点）**

| 字段 | 填什么 |
|---|---|
| 类型 | `http-response` |
| 表达式 | `https://one.google.com/ai?` |
| 值 | `g1\.ios\.20tb\.m\.v2 com.google.GoogleMobile.30tb.m` |

**条目 2（30T 锚点）**

| 字段 | 填什么 |
|---|---|
| 类型 | `http-response` |
| 表达式 | `https://one.google.com/ai?` |
| 值 | `com\.google\.one\.30tb\.m com.google.GoogleMobile.30tb.m` |

值里是**两个东西，中间一个空格**：左边是页面里现在下发的旧编号（正则，点写 `\.`），右边是换成什么（纯文本，点就是点，**别加反斜杠**）。

两条目标都写 `com.google.GoogleMobile.30tb.m`，所以不管页面这一版下发的是 20T 还是 30T 的编号，都会落到同一个 30TB 档。

---

## 这两步不做，前面全白干

**① HTTPS 解密**
配置 → (i) → **HTTPS 解密**
- 开关打开
- 域名加 `one.google.com`
- 证书：生成 → 装描述文件 → **设置 → 通用 → 关于本机 → 证书信任设置** 里把那个开关打开（最容易漏）
- 「通过 HTTP/2 进行中间人攻击」保持**关闭**

**② 出口必须是土区**
风控看 IP，不看 Google 账号地区。节点不是土耳其，改写成功了照样弹「无法完成购买」。

---

## 上车流程

1. 小火箭连上，土区节点，模块/规则已启用
2. 开 **Google One** App（拉不起来再依次试 Gemini → Google → Google Drive）
3. 进订阅页，**页面上的价格不会变**，别在这看
4. 直接点 **5X** 那一栏的订阅
5. 跳到 App Store 付款弹窗 —— **这里才显示 ₺2949.99**，对上了就付

付款走 Apple，**决定价格的是 Apple ID 的地区**，Google 账号只负责最后挂容量。土区 Apple ID + 土区礼品卡自备。

---

## SKU 对照（2026-12-01）

| SKU | App Store 显示名 | 土区价格 | 说明 |
|---|---|---|---|
| `com.google.GoogleMobile.30tb.m` | Google AI Ultra (30 TB) | **₺2949.99** | 本配置的目标 |
| `com.google.GoogleMobile.20tb.m` | Google AI Ultra (20 TB) | **₺1989.99** | 5X，把目标里的 30 换成 20 |
| `com.google.one.30tb.m` | Google AI Ultra (30 TB) | ₺2949.99 | 页面现下发的编号，条目 2 的源 |
| `com.google.one.30tb.m.iog` | Google AI Ultra (30 TB) | ₺2949.99 | 同价备用 |
| `com.google.one.20tb.m` | Google AI Ultra (20 TB) | ₺1989.99 | |
| `g1.ios.20tb.m.v2` | — | — | 5X 入口带的旧编号，条目 1 的源 |
| `com.google.one.30tb.ai.pro.m` | Google AI Ultra (30 TB) | ₺8999.99 | 正价对照，看到这个数就是没改成功 |

---

## 拉不起来？按这个顺序排查

| 现象 | 原因 |
|---|---|
| 一直 ₺8999.99 | 证书没信任 / HTTP/2 MITM 开着 / 模块没启用 / 解密域名里没加 `one.google.com` |
| 完全没反应，页面照旧 | 类型选成了 `http-request`，必须是 `http-response` |
| 提示「无法完成购买」 | 节点不是土区，或被风控（新号、刚改区常有 72 小时冷却） |
| 显示还是原价 | 正常。价格只在 **App Store 付款弹窗** 变 |
| 条目 2 生效后编号变怪 | `com.google.one.30tb.m.iog` 也会被前缀命中，去掉条目 2 只用条目 1 即可 |

---

## 时效与风险

- 这是**套利不是漏洞**：Google 随时可以换编号、涨价、清算。11 月那批 `30tb.ai.pro.m → 30tb.m` 的写法已经失效，锚点变了就换源，目标 `com.google.GoogleMobile.30tb.m` 不变。
- 走 Apple 收银台，退款基本拿不回来；礼品卡渠道还有黑卡风险。
- 一个 Apple ID 能挂多个，但同一个 App 里通常只能开一个订阅；想开多个换 App 或换 Apple ID。
- 本仓库只记录配置写法，不保证任何价格、周期、权益。

---

## 仓库结构

```
module/
  g1-sku-lazy.sgmodule          主推：20T + 30T 双锚点
  g1-sku-lazy-strict.sgmodule   同上 + QUIC 拦截（拉不起时用）
  g1-ultra-5x.sgmodule          可选派生：目标换 20TB，1989.99 里拉的 5X
conf/
  正文重写-手动填写.txt           照抄进小火箭 GUI 的版本
docs/
  踩坑清单.md                    原理链路与排错补充
```

参考来源：LINUX DO `t/3219157`（11 月主线）、`t/3279700`（12-01 新锚点）、`t/3213901`（SKU 价格表）。

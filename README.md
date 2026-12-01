# 小火箭懒人配置 · 土区 Google AI Ultra（20X / 5X）

> 2026-12-01 实测锚点版本。**点「5X」的订阅按钮，付款弹窗给的是 ₺2949.99 的 20X。**
> 规则就一条，别多想。

---

## 30 秒上手（装模块，最省事）

小火箭 → 首页 → **模块** → 右上角 `+` → 粘贴下面这条 → 保存 → 回首页重连一次 VPN：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-ultra-20x.sgmodule
```

拉不起价格（一直 ₺8999）就换严格版，多一条 QUIC 拦截：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-ultra-20x-strict.sgmodule
```

只要 5X（₺1989.99）不要 20X，用这个：

```
https://raw.githubusercontent.com/zxc125643/g1-sku-lazy/main/module/g1-ultra-5x.sgmodule
```

> GitHub 直链被墙时换 jsDelivr：
> `https://cdn.jsdelivr.net/gh/zxc125643/g1-sku-lazy@main/module/g1-ultra-20x.sgmodule`

**模块只管改写，证书还得你自己装**（下面第 2 步，装过一次就行）。装上模块后回订阅页看价格还是原价、付款弹窗也没变，就别在模块上耗了，直接用下面的手动版——手动版是最原始的写法，一定生效。

---

## 手动版（不装模块，照着你截图那样填）

配置 → 当前配置右边 **(i)** → **正文重写** → `+`

| 字段 | 填什么 |
|---|---|
| 类型 | `http-response` |
| 表达式 | `^https://one\.google\.com/ai\?.*$` |
| 值 | `g1\.ios\.20tb\.m\.v2 com.google.GoogleMobile.30tb.m` |

**值里是两个东西，中间一个空格**：左边是「要找的旧编号」（正则，点要写 `\.`），右边是「换成什么」（纯文本，点就是点，**别加反斜杠**）。这一条填反了 90% 的人拉不出来。

做 5X 就把右边换成 `com.google.GoogleMobile.20tb.m`，两条别同时开。

---

## 然后这两步不做，前面全白干

**① HTTPS 解密**
配置 → (i) → **HTTPS 解密**
- 开关打开
- 域名加 `one.google.com`
- 证书：生成 → 装描述文件 → **设置 → 通用 → 关于本机 → 证书信任设置** 里把那个开关打开（这步最容易漏）
- 「通过 HTTP/2 进行中间人攻击」保持**关闭**

**② 出口必须是土区**
风控看的是 IP 不是 Google 账号地区。节点不是土耳其，改写成功了照样弹「无法完成购买」。规则出口选中土区节点。

---

## 上车流程

1. 小火箭连上，土区节点，模块/规则已启用
2. 开 **Google One** App（拉不起来再依次试 Gemini → Google → Google Drive）
3. 进订阅页，**页面上的价格不会变**，别在这看
4. 直接点 **5X** 那一栏的订阅
5. 跳到 App Store 付款弹窗 —— **这里才显示 ₺2949.99**，对上了就付

付款走 Apple，所以**决定价格的是 Apple ID 的地区**，Google 账号只负责最后挂容量。土区 Apple ID + 土区礼品卡（oyunfor 之类）自备。

---

## 当前 SKU 对照（2026-12-01）

| SKU | App Store 显示名 | 土区价格 | 说明 |
|---|---|---|---|
| `com.google.GoogleMobile.30tb.m` | Google AI Ultra (30 TB) | **₺2949.99** | 20X，本仓库目标 |
| `com.google.GoogleMobile.20tb.m` | Google AI Ultra (20 TB) | **₺1989.99** | 5X |
| `com.google.one.30tb.m` | Google AI Ultra (30 TB) | ₺2949.99 | 页面现在自己下发的编号，也是备用锚点 |
| `com.google.one.30tb.m.iog` | Google AI Ultra (30 TB) | ₺2949.99 | 同价备用 |
| `com.google.one.20tb.m` | Google AI Ultra (20 TB) | ₺1989.99 | |
| `com.google.one.30tb.ai.pro.m` | Google AI Ultra (30 TB) | ₺8999.99 | 正价对照，看到这个数就是没改成功 |
| `g1.ios.20tb.m.v2` | — | — | 页面里 5X 入口带的旧编号，被我们换掉的那个 |

**为什么点 5X 却能开 20X**：`/ai?` 响应里 5X 入口挂的还是老 iOS 编号 `g1.ios.20tb.m.v2`，把它整体替换成 `GoogleMobile.30tb.m`，App 就拿 30TB 的编号去收银台下单，权益按容量映射成 20X。所以按钮位置和最终档位是两回事。

---

## 拉不起来？按这个顺序排查

| 现象 | 原因 |
|---|---|
| 一直 ₺8999.99 | 规则没生效：证书没信任 / HTTP/2 MITM 开着 / 表达式写成 `https://one.google.com/ai?` 少了 `\?.*$` |
| 完全没反应，页面照旧 | 模块没启用；或 MITM 域名里没加 `one.google.com` |
| 提示「无法完成购买」 | 节点不是土区，或被风控（新号/刚改区常有 72 小时冷却） |
| 显示还是原价 | 正常。价格只在 **App Store 付款弹窗** 变，页面上永远原价 |
| 改了但价格没动 | 类型选成 `http-request` 了，必须是 `http-response` |
| 5X 能开、20X 不能 | 锚点被换掉了，翻 `conf/正文重写-手动填写.txt` 里的备用锚点逐个试 |

---

## 时效与风险（自己心里有数）

- 这是**套利不是漏洞**：Google 随时可以换编号、涨价、清算。11 月那批 `30tb.ai.pro.m → 30tb.m` 的写法现在已经失效，本仓库留了 `module/` 之外的备用锚点，锚点没了自己换。
- 走 Apple 收银台，**退款基本拿不回来**；礼品卡渠道还有黑卡风险。
- 一个 Apple ID 能挂多个，但同一个 App 里通常只能开一个订阅；想开多个换 App（Google One / Gemini / Google / Drive）或换 Apple ID。
- 本仓库只记录**能复现的配置写法**，不保证任何价格、周期、权益，也不替你判断值不值。

---

## 仓库结构

```
module/
  g1-ultra-20x.sgmodule          主推，一条规则
  g1-ultra-20x-strict.sgmodule   同上 + QUIC 拦截（拉不起时用）
  g1-ultra-5x.sgmodule           5X 版
conf/
  正文重写-手动填写.txt            照抄进小火箭 GUI 的版本，含备用锚点
docs/
  踩坑清单.md                     排错与原理补充
```

参考来源：LINUX DO `t/3219157`（11 月主线）、`t/3279700`（12-01 新锚点）、`t/3213901`（SKU 价格表）。

# JouleDog 铸造前端

参考 BAYC 那套「暗底 + 大字 + 作品墙」的版式，改成焦耳链宠物狗（同号配对）的铸造页。
纯静态，一个 `index.html`，可以直接挂任意静态托管（GitHub Pages / Vercel / Cloudflare Pages / 自己的 nginx）。

## 图片与属性（2026-12-30 改）

- **宠物狗图 = 以太坊 BAKC #同号**（`bakc-dogs/jpg/NNNN.jpg`）
- **生化猿图 = 以太坊 MAYC #同号**（`mayc-mutants/jpg/NNNN.jpg`）
- 属性表：`data/bakc.json`（宠物狗 8 槽位）、`data/mayc.json`（生化猿）、`data/bayc.json`（原猿，兜底）
- 全部走 jsDelivr（`cdn.jsdelivr.net/gh/...@main/`），开 CORS、可缓存 7 天；**不落本仓库**，省体积
- 想换图源：改 `CFG.imgDog` / `CFG.imgMutant` 两个前缀即可

## 档位（已定稿，覆盖全部 10000 个编号）

按无聊猿**官方稀有排名**（以太坊 BAYC `rarity_rank`，1 = 最稀有）切：

| 档 | 排名区间 | 数量 | 价 |
|---|---|---|---|
| T1 传说 | 1–500 | 500 | 100 WJ |
| T2 史诗 | 501–2000 | 1500 | 50 WJ |
| T3 稀有 | 2001–5000 | 3000 | 25 WJ |
| T4 普通 | 5001–10000 | 5000 | 10 WJ |

加权均价 25 WJ，狗全铸完 = 250,000 WJ。
`data/tiers.json`（10000 长度）、`data/ranks.json`（10000 长度）、`data/locked.json`（648 个未铸猿编号）由 `~/JouleApe/frontend/data/` 直接读。

> 注：`locked.json` 会随猿被补铸而过期，正式上线前用 `build_tiers.py` 重算一次。

## 文件

- `index.html` —— 全部页面 + 样式 + 逻辑（无构建步骤）
- `data/tiers.json` `data/ranks.json` `data/locked.json`
- `data/bakc.json` `data/mayc.json` `data/bayc.json`
- `vendor/ethers.umd.min.js` —— 自托管，不依赖 CDN
- 依赖：无

## 接真链接线（3 步）

1. 部署 `宠物狗合约.sol` → 拿到地址填进 `index.html` 的 `CFG.dogAddress`
2. `CFG.apeAddress` / `CFG.wjAddress` 已填好（无聊猿 `0x6753…2B73`，WJ `0x7fba…c6AD`）
3. 上线前重新生成 `data/tiers.json` / `locked.json`（猿数量在变）并公示 7 天

`CFG.dogAddress` 为空 → 自动进**演示模式**（假数据、假钱包、点铸造只模拟成功），方便看效果。

## 现在支持的功能

- 钱包连接 + 自动切链/加链（chainId 3666，RPC `https://rpc.jnsdao.com:8503`）
- 形态切换：**宠物狗（BAKC 图）/ 生化猿（MAYC 图）**，弹层里同时给「同号另一形态」的小图对照
- 编号搜索、档位筛选、"我的"筛选
- 卡片墙：编号 + 档位角标；未铸造猿的编号显示 LOCKED
- 详情弹层：以太坊原图 + 同号对照 + 真实属性（背景/毛色/眼睛/嘴/衣服…）+ 原猿排名 + 价格 + 状态
- 铸造流程：`canMint` 预检 → WJ `approve`（不足额才发）→ `mint(tokenId)` → 等回执

## 上线前 checklist

- [ ] `CFG.dogAddress` 填真地址，确认 `modeTag` 显示"链上数据"
- [ ] 重新生成 `data/tiers.json` + `data/locked.json`（猿又被补铸了），并公示 7 天
- [ ] 全站 HTTPS（否则部分钱包拦截注入）
- [ ] `refreshMine()` 目前用 `getLogs` 从 0 扫，铸得多以后建议换索引服务
- [ ] 图片与属性是**以太坊官方图**做参照；对外公开传播前确认版权口径（见 `报告/JouleApe_第二期_计划书_20261230.md` 第 7 节）

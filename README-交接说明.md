# 项目交接包 · 南京西路咖啡选址智能分析

> 2026 高德空间智能开发者大赛 V2 申报作品 | 参赛者：邱振刚
> 打包日期：2026-12-27

## 一、线上资产（公网可访问）

| 资产 | 链接 |
|---|---|
| 作品官网（QwenWork Pages） | https://qq6d28d2.qwenwork.host/ |
| 千舆 3D 决策沙盘（作品本体） | https://lbsai.amap.com/share/chat/s_d1V9eIyx8T8YcB1q |
| B站专栏复盘文章 | https://www.bilibili.com/read/cv54579013 |
| 去探索项目展示页 | https://qutansuo.cn/events/01a254ab-5f22-7610-831b-d352d7cc0453/projects/01a2b204-acd2-77bf-ab8c-0edac9bc3b67 |
| 高德内容收集表（已提交） | https://survey.amap.com/apps/zhiliao/4xjdovuwc |
| 大赛报名页（去探索） | https://qutansuo.cn/e/01a254ab-5f22-7610-831b-d352d7cc0453 |
| 千舆大赛任务页 | https://lbsai.amap.com/contests/tantuzhe |

## 二、关键状态

- 千舆 V2 作品提交编号：`0e23610b-495e-4f3e-8f6d-d51dfaf1d9cd`（2026-12-24 16:24）
- 千舆参赛积分：2,000（有效期至 2027/02/22 01:47）+ 15,000（有效期至 2027/02/22 15:54）
- V1 图知认证：已达标（3/3 对话 + HTML 报告）；V2 图师：已提交待评审
- 去探索报名：已通过（账号「小浣熊」，手机 18221983884，UID 对应邮箱 cp***@gmail.com）
- 200 美金 token：等主办方周日 22:00 批次统一发放（资格已满足：来源渠道=去探索 + 本周完成 V2 提交）

## 三、目录说明

- `website/` — 作品官网源码（QwenWork Pages 仓库的 App.tsx + 纯 HTML 版 index.html + 三张图；纯 HTML 版可双击直接打开）
- `materials/` — 三篇发布文案（公众号长文 / 掘金CSDN技术复盘 / 小红书图文+配图方案）
- `xhs-*.png` — 小红书 4 张 1080×1440 数据卡（封面/竞争版图/Top3/零代码流程）
- `poster.png` — 16:9 提交海报（已上传至去探索）
- `作品方案文档-*.docx` — 已提交千舆 V2 的方案文档（1,900+ 字）
- `符合性声明-已预填-待签字.docx` — 合规声明模板（签字栏留空）
- `b站专栏发布截图.png` — survey 表已提交的发布截图

## 四、本地复现官网（两种方式）

方式 A（纯静态，零依赖）：直接用浏览器打开 `website/index.html`。

方式 B（React 版，与线上一致）：
```bash
npm create vite@latest site -- --template react-ts && cd site
# 用 website/App.tsx 替换 src/App.tsx，hero.png/comp.png/top3.png 放入 public/
npm install && npm run dev
```

## 五、待办清单（按优先级）

1. ⏳ 关注周日 22:00 前 token 发放（去探索站内信 + cp***@gmail.com）
2. 📱 小红书发布：用 materials/发布物料-03 的正文 + xhs-1~4 四张图，发布后把链接+截图补交给高德 survey（若表单锁定，联系主办方补充渠道 2）
3. ✏️ B站文章尾部补官网链接：member.bilibili.com → 内容管理 → 专栏 → 编辑 → 文末加 `作品官网：https://qq6d28d2.qwenwork.host/`
4. ✏️ 去探索项目页「编辑信息」补充说明里加官网链接
5. 🏪 等评审公示；V2 认证通过后咖啡券 + 15,000 奖励积分由运营发放
6. 📌 实地核查建议：Top1 愚园路申乐大厦片区（本次为网格代理点，需现场看铺核价）

## 六、账号备忘

- 千舆/高德开放平台：手机 18221983884 短信登录（未设密码）
- 去探索：手机 18221983884（账号「小浣熊」，绑定 cp***@gmail.com）
- B站：Michael-lab（UID 108682014）

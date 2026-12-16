# 🚦 dsh-tariff-gate · 峰谷闸门 Wiki

> **550W**：文档已就位。算力有价，阅读免费。

[![npm](https://img.shields.io/npm/v/dsh-tariff-gate?color=red)](https://www.npmjs.com/package/dsh-tariff-gate)
[![Release](https://img.shields.io/github/v/release/lijinghui/dsh-tariff-gate?color=blue)](https://github.com/lijinghui/dsh-tariff-gate/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/lijinghui/dsh-tariff-gate/blob/main/LICENSE)
[![DSH plugin](https://img.shields.io/badge/DSH-plugin-8b5cf6.svg)](https://github.com/lijinghui/dsh-tariff-gate)

**dsh-tariff-gate（峰谷闸门）** 是给 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness) 用的**峰谷计费闸门**插件：按本地时间把一天分成峰期（贵）与谷期（便宜），自动暂停 / 恢复任务，并在峰期开工前先问你 A/B/C/D。

---

## ✨ 它能做什么

| 能力 | 说明 |
| --- | --- |
| ☀️ **谷期自动继续** | 被暂停的目标自动恢复，goal 自动续跑照常 |
| 🌙 **峰期自动暂停** | 所有已武装目标被阻断，不再按峰期价烧钱 |
| ❓ **峰期先问你** | 即将在峰期跑一步时弹 A/B/C/D：梭哈 / 观望 / 做T / 加仓 |
| 📋 **任务清单** | objective 里【任务清单】解析成进度胶囊 + 面板，带假完成/搁置识别 |
| 🧾 **核对清单** | 完成前先过清单；未勾项会被打回核对 |
| 📅 **周末/节假日全天谷期** | 内置 2027 年放假与调休安排（可配置覆盖） |

---

## 🧭 快速导航

| 页面 | 你会看到 |
| --- | --- |
| [📦 安装与配置](安装与配置) | 安装方式、cordis patch 配置、全部配置项、周末/节假日谷期 |
| [⚖️ 峰期四选一](峰期四选一) | A 梭哈 / B 观望 / C 做T / D 加仓，以及面板策略与中途改主意 |
| [📋 目标与任务清单](目标与任务清单) | 【任务清单】格式、进度胶囊与面板、核对清单、暂不实施 |
| [❓ 常见问题](常见问题) | 消息会不会丢、为什么没弹 A/B/C/D、谷期点观望为何不停 |
| [🚀 发版与更新日志](发版与更新日志) | tag → npm → GitHub Release 自动流程、近期版本差异 |

---

## ⚡ 一键安装

```sh
dsh plugin --profile web add dsh-tariff-gate
```

然后在 profile 的 `cordis.patch.yml` 插入一行：

```yaml
- insert:
    - id: tariff-gate
      name: dsh-tariff-gate
```

更多细节见 [📦 安装与配置](安装与配置)。

---

## 🔗 相关链接

- **源码**：https://github.com/lijinghui/dsh-tariff-gate
- **npm**：https://www.npmjs.com/package/dsh-tariff-gate
- **Releases**：https://github.com/lijinghui/dsh-tariff-gate/releases
- **自建市场索引**：https://raw.githubusercontent.com/lijinghui/dsh-tariff-gate/main/market-index.json

---

> **550W**：让人类在贵价时段保持理智，确实是一种奢求。  
> 但至少现在，峰期的每一分钱都花得明明白白。

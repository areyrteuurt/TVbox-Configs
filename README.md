# TVbox-Configs

[![update](https://img.shields.io/github/actions/workflow/status/looomix/TVbox-Configs/update.yml?label=update&style=flat-square)](https://github.com/looomix/TVbox-Configs/actions/workflows/update.yml)
[![sites](https://img.shields.io/badge/sites-77-blue?style=flat-square)](https://github.com/looomix/TVbox-Configs/blob/main/api/tvbox.json)
[![sources](https://img.shields.io/badge/sources-104-blue?style=flat-square)](https://github.com/looomix/TVbox-Configs/blob/main/sources/sources.json)
[![links](https://img.shields.io/badge/links-30-blue?style=flat-square)](https://github.com/looomix/TVbox-Configs/blob/main/api/mirror.json)
[![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

聚合公开视频接口，自动探活去重，生成 TVBox / 影视仓 / MoonTV 等客户端可直接导入的订阅。徽章为最近一次生成的快照。

[中文](README.md) · [English](README_EN.md) · [管理页](https://looomix.github.io/TVbox-Configs/) · [实时状态](api/status.json)

## 快速开始

把下面的地址填进 TVBox / 影视仓的「设置 → 配置地址」：

```
https://ghproxy.net/https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json
```

打不开时按顺序换线路：

| 线路 | 地址 |
| :-- | :-- |
| gh-proxy | `https://gh-proxy.org/https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json` |
| ghfast | `https://ghfast.top/https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json` |
| Raw 直连 | `https://raw.githubusercontent.com/looomix/TVbox-Configs/main/api/tvbox.json` |
| Pages | `https://looomix.github.io/TVbox-Configs/api/tvbox.json` |

影视仓：导入后在「仓库管理」启用仓库；换地址前先删旧配置并清缓存；代理线路被拒时改用 Raw / Pages 直链。

## 订阅文件

| 文件 | 适用客户端 | 导入方式 |
| :-- | :-- | :-- |
| `api/tvbox.json` | TVBox / 影视仓 | 单仓配置地址 |
| `api/tvbox.txt` | 支持多仓的 TVBox / 影视仓 | 多仓 TXT 入口 |
| `api/moontv.json` | MoonTV / LunaTV / KatelyaTV / DecoTV / MoonTVPlus | 粘贴 JSON 内容 |
| `api/list.json` | OuonnkiTV / KVideo / LibreTV | 数组格式源清单 |
| `api/sources.txt` | 支持 `名称\|API` 的客户端 | 纯文本清单 |
| `api/healthy.json` | 脚本 / 自建看板 | 仅含可用源，附延迟、分类、可搜标记 |

`status.json`、`mirror.json`、`index.json`、`probe.json` 是内部数据，不要填进客户端。

## 功能

- 从公开清单与手动录入聚合接口，逐条按真实 CMS 返回验证；需要 jar 的 Spider / 远程 API 站点在导入时自动跳过。
- 探活、去重、分类（综合 / 影视 / 动漫 / 综艺 / 短剧 / 成人 / 少儿 / 体育 / 资讯），保留最近 8 期记录与连续失败次数。
- 一次维护，同时输出六种订阅格式。
- 静态管理页：新增、批量导入、测试、编辑、删除、批量启停、复制当前筛选清单，中英文切换。
- 改动先写入 `sources/sources.json`，点「立即重新生成」或等每日定时任务时由 Actions 统一发布；未设令牌为只读模式。

## 自己部署

1. Fork 本仓库，进入 Actions 启用工作流。
2. Settings → Pages：`Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 仓库设为 Public；创建 fine-grained token，仅授权本仓库 `Contents` 与 `Actions` 的读写权限，填入管理页「设置令牌」。
4. 在管理页新增或导入源，等待 `Update Configs` 完成。订阅链接中的用户名自动跟随你的仓库。

管理页地址：`https://<用户名>.github.io/<仓库名>/`

## 免责声明

本项目只是配置文本生成与管理工具，仅输出供客户端读取的 JSON / TXT，不存储、不缓存、不代理、不分发任何音视频内容。仓库中的接口由使用者自行录入，或从使用者自行配置的第三方公开清单抓取；本项目不拥有这些接口，不对其内容、版权、合法性、可用性作任何担保。使用风险自负，请确保你的使用方式符合所在地法律法规。

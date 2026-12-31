---
name: multi-search-engine
description: "当用户要求对比多个搜索引擎的结果、交叉核实资料或比较不同地区的检索结果时使用。"
---

> **本仓库使用说明**　上游清单列出了搜索引擎，但未附带下文提到的 `config.json`。缺少配置时，仅通过当前环境可用的搜索工具检索，按来源列出链接，比较相符与冲突之处。只说明实际使用的引擎。若无法指定引擎或无法联网，请说明限制。

# multi-search-engine
> 多搜索引擎聚合查询——17 个搜索引擎一站式检索

## 使用场景
- 需要同时搜索国内外多个引擎
- 获取不同搜索引擎的结果对比
- 区域性搜索（CN vs Global）

## 支持引擎
| 区域 | 引擎 |
|------|------|
| CN | 百度、Bing CN、360、搜狗、头条搜索、微信搜狗、集思录 |
| Global | Google、Google HK、DuckDuckGo、Yahoo、Startpage、Brave、Ecosia、Qwant、WolframAlpha |

## 配置
- 配置文件：`config.json`
- URL 模板：`{keyword}` 占位符

## 相关文件
- `config.json` — 搜索引擎配置列表

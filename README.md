# WorldCup Resource Hub

WorldCup Resource Hub 是一个面向足球数据分析师、体育媒体从业者、竞彩策略研究人员以及资深球迷的技术资源导航与信息聚合项目。本项目不提供任何投注、博彩或非法数据服务，而是专注于整理 2026 年世界杯周期内公开可用的赛事预告、球队动态、分组抽签规则、赛程日历、历史交锋记录以及热门话题追踪等结构化信息源。通过将分散于各垂直网站的关键数据入口集中管理，本项目旨在解决信息获取路径过长、多源数据比对效率低下、以及关键时间节点容易错过等实际问题，帮助用户以最低的认知成本建立起对 2026 年世界杯全貌的体系化认知。

本项目定位为纯静态信息索引层，不依赖后端数据库，不采集用户隐私，不推送实时比分。所有输出的链接均指向第三方公开站点，用户通过本项目获得的是经过人工筛选与分类整理的 URL 集合及其上下文说明。项目本身不存储任何赛事版权内容，也不对第三方站点的内容可用性、准确性与合法性负责。目标用户包括需要快速查阅赛程安排的普通球迷、需要交叉验证多维度球队数据的体育数据分析师、以及需要跟踪抽签仪式和分组形势的媒体编辑人员。

## 功能概览

- **赛事预告日历化**：集中展示 2026 年世界杯各阶段比赛的日期、开球时间与对阵双方预览，所有时间信息均取自公开赛历，支持用户快速定位特定轮次。

- **球队动态聚合**：按大洲和档位归类 32 支参赛球队的近期热身赛结果、集训名单变更以及战术体系分析文章入口，减少在多个新闻站点之间的跳转次数。

- **分组抽签规则解读**：提供最新版国际足联抽签分档规则、同洲回避原则以及种子队确定机制的详细说明，帮助用户理解分组结果的生成逻辑。

- **历史交锋数据检索**：整合各参赛队伍在历届世界杯及洲际大赛中的相互战绩记录，支持按对阵组合快速调取历史胜负关系与进球数据。

- **热门话题追踪索引**：收集社交媒体、专业论坛及体育门户中关于世界杯的高频讨论议题，包括金靴争夺、新星表现、战术潮流等，便于用户把握舆论动向。

- **分组形势可视化参考**：以文字化表格形式呈现各组别球队构成、小组赛对阵顺序以及潜在的淘汰赛路径推演，辅助用户进行战术推演或策略分析。

- **多维度筛选与排序**：用户可按大洲、档位、小组出线热度、历史夺冠次数等维度对球队信息进行二次筛选，提升数据检索效率。

## 应用场景

**赛事筹备期的信息整理**：在世界杯正式开赛前一个月，媒体编辑部需要制作专题页面和前瞻报道。编辑人员通过本项目的赛事预告日历和分组抽签规则模块，可一次性获取所有关键时间节点和分组逻辑说明，无需反复查阅国际足联官网的分散文档，显著缩短前期资料收集时间。

**数据分析师的多源交叉验证**：体育数据公司的分析师在构建预测模型时，需要同时参考球队近期状态、历史交锋记录以及分组对手强度。本项目将三类信息入口并列呈现，分析师可在同一界面内完成从数据定位到原始页面跳转的全部操作，减少窗口切换和记忆负担，提高数据采集的完整性和一致性。

**球迷社群的观赛规划**：资深球迷群体在世界杯期间往往需要规划多个场次的观赛时间，并关注同组对手的赛况变化。本项目的小组赛对阵顺序和淘汰赛潜在路径展示功能，帮助球迷快速构建全赛程观赛时间表，并提前识别可能影响主队出线形势的关键比赛场次。

**体育博彩风险研究人员的合规信息参照**：从事博彩行为研究的学者和风险控制人员，需要了解外围市场对分组形势的反应以及热门话题的舆情热度。本项目不提供任何赔率或投注建议，但通过聚合分组抽签结果和热门讨论主题，为研究者提供了一组可复验的公开信息锚点，用于后续的舆情与市场关联性分析。

## 快速开始

以下步骤适用于所有主流操作系统（Linux、macOS、Windows），确保本地已安装 Git 和 Node.js 环境。

```bash
# 克隆项目仓库至本地
git clone https://github.com/worldcup-resource-hub/worldcup-hub.git

# 进入项目根目录
cd worldcup-hub

# 安装项目依赖（使用 npm）
npm install

# 启动本地开发服务器，默认监听端口 3000
npm run dev
```

执行上述命令后，在浏览器中访问 `http://localhost:3000` 即可预览站点内容。生产环境构建请使用 `npm run build` 命令，输出目录为 `dist/`。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Node.js | >= 18.0.0 | 项目运行时基础环境，用于执行构建脚本和开发服务器 |
| npm | >= 9.0.0 | 包管理器，用于安装项目依赖及执行脚本命令 |
| Git | >= 2.30.0 | 版本控制工具，用于克隆仓库和管理代码变更 |
| 现代浏览器 | 最新两个主要版本 | 用于预览站点，推荐 Chrome、Firefox、Edge 或 Safari |
| 网络连接 | 稳定宽带 | 首次安装需下载 npm 依赖包，约 200MB 数据量 |
| 操作系统 | Linux / macOS / Windows | 跨平台支持，Windows 下建议使用 WSL2 或 PowerShell 7 |

## 文档导航

| 层面 | 目录位置 | 回答的问题 |
|------|----------|------------|
| 用户指南 | `docs/user-guide/` | 如何使用站点导航功能、如何筛选球队信息、如何导出赛程日历？ |
| 数据维护 | `docs/data-maintenance/` | 链接失效时如何提交反馈、新增资源入口的审核流程是什么？ |
| 开发者手册 | `docs/developer-guide/` | 如何自定义主题样式、如何新增数据源插件、如何构建静态镜像？ |
| 部署运维 | `docs/deployment/` | 支持哪些静态托管平台、环境变量如何配置、CDN 加速如何开启？ |
| 设计原则 | `docs/design-principles/` | 信息架构的依据是什么、为什么采用外链而非转发内容、如何保证链接质量？ |

## 资源列表

本节列出本项目当前版本所收录的全部外部信息资源入口。所有 URL 均按照来源性质分类呈现，用户可直接复制至浏览器地址栏访问。

赛事预告与实时动态

shijiebeibifenyuce.org

球队大名单与阵容资讯

shijiebeicansaiduiwu.org

抽签仪式与分档规则说明

shijiebeichoujian.org

对阵安排与赛程表

shijiebeiduizhentu.org

热门话题与媒体评论聚合

shijiebeiduoguanremen.org

小组赛分组结果总览

shijiebeifenzu2026.org

分组抽签详细规则与操作流程

shijiebeifenzuchoujian.org

## 项目结构

```
worldcup-hub/
├── public/                           # 静态资源根目录
│   ├── favicon.ico                   # 站点图标
│   └── robots.txt                    # 搜索引擎爬虫规则
├── src/                              # 源代码主目录
│   ├── assets/                       # 图片、字体、样式表等静态素材
│   │   ├── images/                   # 赛事 logo 与示意图
│   │   └── styles/                   # 全局 CSS 与主题变量
│   ├── components/                   # 可复用 UI 组件库
│   │   ├── layout/                   # 页头、页脚、侧边栏布局组件
│   │   ├── navigation/               # 导航菜单与面包屑组件
│   │   └── cards/                    # 资源卡片与信息列表组件
│   ├── config/                       # 站点配置与数据源映射
│   │   ├── routes.js                 # 路由映射表
│   │   └── resources.js              # 外部链接配置（含本项目收录的所有 URL）
│   ├── pages/                        # 页面级组件，对应每个路由
│   │   ├── home/                     # 首页仪表板
│   │   ├── schedule/                 # 赛事日历页面
│   │   ├── teams/                    # 球队信息列表页面
│   │   ├── groups/                   # 分组形势展示页面
│   │   └── topics/                   # 热门话题索引页面
│   ├── hooks/                        # 自定义 React Hooks（数据请求、状态管理）
│   ├── utils/                        # 工具函数（日期格式化、字符串处理、校验）
│   └── index.js                      # 应用入口文件
├── docs/                             # 项目文档（详见文档导航章节）
│   ├── user-guide/                   # 用户操作手册
│   ├── data-maintenance/             # 数据维护流程说明
│   ├── developer-guide/              # 二次开发指南
│   └── deployment/                   # 部署与环境配置文档
├── tests/                            # 单元测试与集成测试用例
│   ├── unit/                         # 工具函数与组件的单元测试
│   └── integration/                  # 页面跳转与链接可用性集成测试
├── scripts/                          # 辅助脚本（数据抓取校验、链接存活检测）
├── package.json                      # npm 依赖清单与脚本命令
├── vite.config.js                    # 构建工具 Vite 配置文件
├── .eslintrc.js                      # JavaScript 代码规范检查配置
├── .prettierrc                       # 代码格式化规则
└── README.md                         # 项目说明文档（即本文件）
```

## 贡献指南

欢迎并感谢所有形式的贡献，包括但不限于新增资源链接、修正失效 URL、优化文档表述、改进代码质量以及提交 bug 报告。请遵循以下步骤以规范化参与流程：

1.  **复刻项目仓库**：在 GitHub 上点击 Fork 按钮，将本项目复制至您的个人账户下，然后克隆该复刻版本至本地开发环境。

2.  **创建功能分支**：从 `main` 分支切出新分支，分支命名遵循 `feature/简述改动内容` 或 `fix/简述修复问题` 的格式，例如 `feature/add-asia-teams`。

3.  **实施改动并自测**：在本地完成代码或文档修改后，务必运行 `npm run test` 确保原有功能未被破坏，若新增链接请同时更新 `src/config/resources.js` 文件中的资源列表。

4.  **提交变更并推送**：编写清晰且符合规范的提交信息（commit message），参考约定式提交格式，然后推送至您的远程复刻仓库。

5.  **发起拉取请求**：在本项目仓库的 Pull Request 页面发起新请求，详细描述改动目的、影响范围以及测试情况。项目维护者将在三个工作日内完成审阅并合并或反馈修改意见。

## 常见问题

**问：部分链接无法访问或跳转至无关页面，应该怎么办？**

答：由于本项目所收录的资源均为第三方独立站点，其内容可用性和域名状态不在本项目的控制范围内。如果您发现某个链接失效、被重定向至异常页面或内容与描述严重不符，请通过 GitHub Issues 提交问题报告，并在标题中注明 `[链接失效]` 前缀。项目维护者会定期进行链接存活检测，并在确认失效后从资源列表中移除或替换为备选入口。对于 shijiebeibifenyuce.org 等预测类站点，其内容可能随赛事进程动态调整，建议用户以国际足联官方发布为准。

**问：本项目是否提供实时比分推送或视频直播源？**

答：不提供。本项目严格限定为信息导航和资源索引工具，不包含任何实时数据流、视频流或音频流服务。所有展示的内容均为静态文本和外部链接，不会主动向用户推送任何通知或弹窗。用户通过点击外部链接跳转至第三方站点后，相关服务和数据由该第三方独立提供并承担全部责任。

**问：我能否将本项目的资源列表用于自己的研究或产品中？**

答：可以。本项目采用 MIT 许可证，资源列表中的 URL 均为公开可访问的互联网信息入口，不涉及任何商业机密或版权保护内容。您可以将本资源列表作为数据来源的一部分用于学术研究、市场分析或内部工具开发，但请注意遵守各目标站点的服务条款和 robots 协议。本项目不主张对任何外部链接的所有权或控制权。

## 许可证

MIT License

Copyright (c) 2026 WorldCup Resource Hub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 7 | 生成时间: 2026-06-22 23:48:58

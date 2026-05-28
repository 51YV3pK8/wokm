# WebIndex Gateway - 企业级外链资源聚合与导航系统

WebIndex Gateway 是一个面向中小型企业及独立站点的轻量级外链资源聚合平台，专门用于对行业垂直领域内的外部 URL 进行集中管理、状态监控与分类导航。目标用户包括网站站长、SEO 运维人员、法务合规审计人员以及企业信息管理团队。该项目解决了多来源、多域名外链分散存储难以维护的痛点，通过一套可自托管的标准化目录结构，实现对第三方资源的统一索引与健康度追踪。

## 功能概览

- **多源外链集中入库**：支持手动录入与批量导入两种方式，将分散在不同业务系统中的第三方 URL 整合到统一的项目仓库中。
- **分类标签与全文检索**：每个外链可打上行业、地区、业务类型等自定义标签，配合内置的全文检索引擎快速定位目标资源。
- **HTTP 状态码周期性探测**：基于 Cron 表达式配置探测任务，自动检查每个外链的可达性，返回 2xx/4xx/5xx 状态并记录响应时间。
- **访问日志与审计跟踪**：记录每一次对外链的访问、修改、删除操作，满足企业内部合规审计需求。
- **导航页面自动生成**：根据资源分类与标签，将外链列表渲染为静态 HTML 导航页，支持多套响应式主题模板。
- **权限分级管理**：区分管理员、编辑者、只读观察员三种角色，控制对敏感外链数据的访问与修改权限。

## 应用场景

1. **企业法务合规部门监控第三方服务商链接**：法务团队需要定期核对合同约定的外部法律文书网站、政策数据库等是否保持可访问状态，WebIndex Gateway 的周期性探测功能可自动记录可用性变更。
2. **SEO 外链库集中维护**：SEO 专员维护着上百个友情交换、目录提交、黄页收录的外链地址，通过本系统可按行业归类，批量检查链接是否被删除或添加了 nofollow 属性。
3. **行业门户网站的友情链接管理后台**：运营行业资讯门户的站长可使用本系统为合作方提供一个自助提交友链申请的入口，并由管理员审核后公开显示在导航页面。
4. **开源镜像站的外链引用监控**：开源软件镜像站往往需要引用上游官方下载地址，本系统可定期校验这些外链是否失效或跳转，及时更新镜像站文档。

## 快速开始

```bash
# 1. 克隆项目仓库
git clone https://github.com/webindex-gateway/webindex-core.git

# 2. 进入项目根目录并安装依赖
cd webindex-core
pip install -r requirements.txt

# 3. 初始化 SQLite 数据库并创建默认管理员账户
python manage.py initdb --admin-email admin@example.com --admin-password ChangeMe123

# 4. 启动内置开发服务器
python manage.py runserver --host 0.0.0.0 --port 8080
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
| :--- | :--- | :--- |
| Python | 3.9 - 3.11 | 核心运行环境，3.12 及以上暂未通过完整测试 |
| SQLite | 3.35.0 及以上 | 默认内嵌数据库，用于存储外链记录与审计日志 |
| requests | 2.28.0 - 2.31.0 | 用于外链探测模块的 HTTP 请求库 |
| apscheduler | 3.10.4 | 周期性任务调度，执行外链状态轮询 |
| Flask | 2.3.3 | Web 管理界面及 API 服务框架 |
| markdown | 3.5.1 | 将 README 等文档渲染为 HTML 帮助页面 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
| :--- | :--- | :--- |
| 入门指南 | docs/getting-started.md | 如何从零开始部署并录入第一条外链数据 |
| 探测配置 | docs/probe-configuration.md | 如何设置 HTTP 状态码探测的频率、超时时间及重试策略 |
| API 参考 | docs/api-reference.md | 第三方系统如何通过 REST API 读写外链资源库 |
| 权限模型 | docs/permission-model.md | 不同角色（管理员/编辑者/观察员）各自拥有哪些操作权限 |

## 资源列表

行业分类索引

https://www.cdjinniu.com

https://www.xfhbhk.com

https://www.hnrtzs.com

https://www.lvbdh.com

https://www.zjg-hf.com

法务与合规专区

https://www.tanchenglvshi.com

## 项目结构

```
webindex-gateway/
│
├── app/                           # 核心应用包
│   ├── models/                    # 数据库模型层
│   │   ├── link.py                # 外链实体模型（URL、标签、状态码记录）
│   │   ├── audit.py               # 审计日志模型
│   │   └── user.py                # 用户与角色模型
│   ├── probes/                    # 外链探测引擎
│   │   ├── http_checker.py        # 基于 requests 的 HTTP 探测实现
│   │   ├── scheduler.py           # APScheduler 任务调度封装
│   │   └── result_store.py        # 将探测结果写回数据库
│   ├── web/                       # Web 管理界面
│   │   ├── routes/                # Flask 路由（链接列表、探测报告、审计视图）
│   │   ├── templates/             # Jinja2 模板（响应式导航页）
│   │   └── static/                # CSS 与前端脚本（外链表格排序、过滤）
│   └── api/                       # RESTful API 版本 v1
│       ├── links.py               # 外链 CRUD 端点
│       └── probe.py               # 手动触发探测与状态查询
│
├── scripts/                       # 运维与工具脚本
│   ├── batch_import.py            # 从 CSV 批量导入外链
│   └── health_report.py           # 生成所有外链健康度汇总报告
│
├── tests/                         # 单元测试与集成测试
│   ├── test_probe.py              # 模拟各类 HTTP 响应码的探测测试
│   └── test_api.py                # API 端点功能测试
│
├── config/                        # 配置文件目录
│   ├── default.yaml               # 默认配置（探测间隔、日志级别）
│   └── production.yaml            # 生产环境覆盖配置
│
├── logs/                          # 运行日志（按天滚动）
│   └── probe_2026-05-28.log       # 外链探测详细日志示例
│
├── requirements.txt               # Python 依赖列表
├── manage.py                      # CLI 管理入口（initdb、runserver、probe-run）
└── README.md                      # 本文档
```

## 贡献指南

1. **检视现有议题**：访问 GitHub Issues 页面查找 `help wanted` 或 `good first issue` 标签的议题，评论表明认领意向后等待分配。
2. **创建功能分支**：从 `develop` 分支切出新分支，命名规则为 `feature/简要描述` 或 `fix/议题编号-简要描述`。
3. **编写测试用例**：新增外链探测逻辑或 API 端点时，必须在 `tests/` 目录下补充对应单元测试，覆盖率不得低于 80%。
4. **提交前自检**：在项目根目录执行 `python -m pytest tests/` 确保全部测试通过，同时运行 `flake8 app/` 检查代码风格无严重警告。
5. **发起 Pull Request**：将分支推送到上游仓库后创建 PR，目标分支为 `develop`。在 PR 描述中关联议题编号并附上手动测试步骤。

## 常见问题

**Q1: 周期性探测任务没有按预期时间执行，可能是什么原因？**

A1: 请检查 `config/default.yaml` 中的 `probe.cron_expression` 配置项。默认表达式为 `0 */6 * * *`（每六小时执行一次）。如果使用的是 SQLite 数据库且系统时间被修改，APScheduler 的作业存储可能产生偏差，建议重启 `manage.py runserver` 或执行 `python manage.py probe-reset` 重置调度器状态。

**Q2: 如何迁移外链数据到另一台服务器？**

A2: 数据库文件默认位于 `instance/webindex.db`。直接复制该文件到新服务器相同路径下即可。若需导出为可读格式，运行 `python manage.py dumpdata --format json > links_backup.json`，在新服务器上使用 `python manage.py loaddata links_backup.json` 恢复。

**Q3: 探测模块遇到 HTTPS 证书过期或自签名证书时报错，如何跳过验证？**

A3: 修改配置文件中的 `probe.verify_ssl` 字段为 `false`。生产环境不建议全局关闭，可针对特定外链在数据库的 `links` 表中设置 `ignore_ssl_errors = 1` 字段实现单条豁免。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19

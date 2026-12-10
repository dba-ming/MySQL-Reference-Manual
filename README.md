# MySQL Reference Manual（5.6 / 5.7 / 8.0 / 8.4 全版本 Markdown 知识库）

> 收录 **MySQL 5.6 / 5.7 / 8.0 LTS / 8.4 LTS** 四个主流大版本的官方参考手册，全量按章节拆分为 **1,239 篇结构化 Markdown 文档**，面向日常 **参数查询、跨版本行为比对、线上故障排查、性能优化、架构学习与 AI 知识检索**。

## 版本导航

| 版本 | 版本定位 | 章节文档数 | 大章节目录（中英对照） | 完整二级目录 | 官方在线文档 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **MySQL 8.4 LTS** | 最新长期支持版本（LTS），含 8.4 参数变更、废弃项清理与新特性 | 331 篇 | [8.4/README.md](8.4/README.md) | [8.4/SUMMARY.md](8.4/SUMMARY.md) | [dev.mysql.com/doc/refman/8.4/en/](https://dev.mysql.com/doc/refman/8.4/en/) |
| **MySQL 8.0 LTS** | 当前主流生产版本，含数据字典、InnoDB 增强、组复制、窗口函数等 | 326 篇 | [8.0/README.md](8.0/README.md) | [8.0/SUMMARY.md](8.0/SUMMARY.md) | [dev.mysql.com/doc/refman/8.0/en/](https://dev.mysql.com/doc/refman/8.0/en/) |
| **MySQL 5.7** | 经典广泛使用版本，适用于 5.7 运维排障及向 8.0/8.4 迁移评估 | 302 篇 | [5.7/README.md](5.7/README.md) | [5.7/SUMMARY.md](5.7/SUMMARY.md) | [dev.mysql.com/doc/refman/5.7/en/](https://dev.mysql.com/doc/refman/5.7/en/) |
| **MySQL 5.6** | 经典历史版本，适用于存量实例维护与跨代升级兼容性对照 | 280 篇 | [5.6/README.md](5.6/README.md) | [5.6/SUMMARY.md](5.6/SUMMARY.md) | [dev.mysql.com/doc/refman/5.6/en/](https://dev.mysql.com/doc/refman/5.6/en/) |

## 高频排查专题直达（跨版本对照）

| 专题 | MySQL 5.6 | MySQL 5.7 | MySQL 8.0 | MySQL 8.4 |
| :--- | :--- | :--- | :--- | :--- |
| **服务端管理与系统参数** | [Ch 5](5.6/docs/chapters/ch05_00-overview.md) | [Ch 5](5.7/docs/chapters/ch05_00-overview.md) | [Ch 7](8.0/docs/chapters/ch07_00-overview.md) | [Ch 7](8.4/docs/chapters/ch07_00-overview.md) |
| **性能优化与执行计划** | [Ch 8](5.6/docs/chapters/ch08_00-overview.md) | [Ch 8](5.7/docs/chapters/ch08_00-overview.md) | [Ch 10](8.0/docs/chapters/ch10_00-overview.md) | [Ch 10](8.4/docs/chapters/ch10_00-overview.md) |
| **InnoDB 存储引擎（锁/事务/Redo/MVCC）** | [Ch 14](5.6/docs/chapters/ch14_00-overview.md) | [Ch 14](5.7/docs/chapters/ch14_00-overview.md) | [Ch 17](8.0/docs/chapters/ch17_00-overview.md) | [Ch 17](8.4/docs/chapters/ch17_00-overview.md) |
| **主从复制（Replication）** | [Ch 17](5.6/docs/chapters/ch17_00-overview.md) | [Ch 16](5.7/docs/chapters/ch16_00-overview.md) | [Ch 19](8.0/docs/chapters/ch19_00-overview.md) | [Ch 19](8.4/docs/chapters/ch19_00-overview.md) |
| **组复制（Group Replication / MGR）** | — | [Ch 17](5.7/docs/chapters/ch17_00-overview.md) | [Ch 20](8.0/docs/chapters/ch20_00-overview.md) | [Ch 20](8.4/docs/chapters/ch20_00-overview.md) |
| **Performance Schema 性能监控** | [Ch 22](5.6/docs/chapters/ch22_00-overview.md) | [Ch 25](5.7/docs/chapters/ch25_00-overview.md) | [Ch 29](8.0/docs/chapters/ch29_00-overview.md) | [Ch 29](8.4/docs/chapters/ch29_00-overview.md) |
| **错误码与常见问题排查** | [Appendix B](5.6/docs/chapters/appendix-b_01-error-message-sources-and-elements.md) | [Appendix B](5.7/docs/chapters/appendix-b_01-error-message-sources-and-elements.md) | [Appendix B](8.0/docs/chapters/appendix-b_01-error-message-sources-and-elements.md) | [Appendix B](8.4/docs/chapters/appendix-b_01-error-message-sources-and-elements.md) |

## 目录结构

```text
MySQL-Reference-Manual/
├── README.md              # 总导航、版本对比与高频专题直达
├── 5.6/                   # MySQL 5.6 官方参考手册（280 篇）
│   ├── README.md          # 5.6 大章节中英对照目录
│   ├── SUMMARY.md         # 5.6 完整二级目录
│   └── docs/chapters/
├── 5.7/                   # MySQL 5.7 官方参考手册（302 篇）
│   ├── README.md
│   ├── SUMMARY.md
│   └── docs/chapters/
├── 8.0/                   # MySQL 8.0 LTS 官方参考手册（326 篇）
│   ├── README.md
│   ├── SUMMARY.md
│   └── docs/chapters/
└── 8.4/                   # MySQL 8.4 LTS 官方参考手册（331 篇）
    ├── README.md
    ├── SUMMARY.md
    └── docs/chapters/
```

## 跨版本快速检索示例

```bash
# 同时检索 5.7 / 8.0 / 8.4 中某个参数的定义与默认值变化
rg -n "innodb_flush_method" 5.7/docs/ 8.0/docs/ 8.4/docs/

# 仅检索 8.0 的锁等待或死锁机制
rg -n "Lock wait timeout exceeded" 8.0/docs/chapters/

# 对比 8.0 与 8.4 的复制参数差异
rg -n "binlog_expire_logs_seconds" 8.0/docs/ 8.4/docs/
```

## 说明

本仓库文档内容依据 MySQL 官方参考手册（[dev.mysql.com/doc](https://dev.mysql.com/doc/)）技术资料整理，仅用于技术查阅、学习与研发运维参考；版权归 Oracle Corporation 及其相关权利人所有。

# MySQL 5.7 Reference Manual（Markdown 知识库版）

> **MySQL 5.7 官方参考手册**的 Markdown 结构化版本，共整理为 **302 篇分章节文档**，面向日常 **参数查询、线上故障排查、性能优化、架构学习与 AI 知识检索**。
>
> - **版本定位**：经典长期广泛使用版本参考手册（适用于 5.7 线上排障、参数核对及向 8.0 迁移评估）
> - **官方在线文档**：[https://dev.mysql.com/doc/refman/5.7/en/](https://dev.mysql.com/doc/refman/5.7/en/)
> - **完整二级目录索引**：[SUMMARY.md](SUMMARY.md)

## 仓库特点

- **按章节精细拆分**：全书按官方章节结构拆分为 `302` 个独立 Markdown 文件，单文件体积适中，便于编辑器浏览与 AI 上下文精准读取。
- **极速全文检索**：纯文本格式，支持通过 `ripgrep (rg)`、`grep`、IDE 全局搜索或 AI 工具秒级定位系统变量、状态指标、SQL 语法与错误码。
- **目录结构清晰**：顶层大纲见下方中英对照目录，完整二级小节导航见 [SUMMARY.md](SUMMARY.md)。

## 目录结构

```text
.
├── README.md          # 仓库说明与大章节中英目录
├── SUMMARY.md         # 完整二级章节目录索引
└── docs/
    └── chapters/      # 按章节拆分的 Markdown 正文（共 302 篇）
```

## 大章节目录（中英对照）

| 章节（English） | 中文说明 |
| :--- | :--- |
| [Preface and Legal Notices](docs/chapters/preface.md) | 前言与法律声明 |
| [Chapter 1 General Information](docs/chapters/ch01_00-overview.md) | 概述与版本说明 |
| [Chapter 2 Installing and Upgrading MySQL](docs/chapters/ch02_00-overview.md) | MySQL 安装与升级 |
| [Chapter 3 Tutorial](docs/chapters/ch03_01-connecting-to-and-disconnecting-from-the-server.md) | 快速入门教程 |
| [Chapter 4 MySQL Programs](docs/chapters/ch04_00-overview.md) | MySQL 常用程序与客户端工具 |
| [Chapter 5 MySQL Server Administration](docs/chapters/ch05_00-overview.md) | MySQL 服务端管理与系统参数 |
| [Chapter 6 Security](docs/chapters/ch06_00-overview.md) | 安全与权限管理 |
| [Chapter 7 Backup and Recovery](docs/chapters/ch07_00-overview.md) | 备份与恢复 |
| [Chapter 8 Optimization](docs/chapters/ch08_00-overview.md) | 性能优化与执行计划 |
| [Chapter 9 Language Structure](docs/chapters/ch09_01-literal-values.md) | SQL 语言结构 |
| [Chapter 10 Character Sets, Collations, Unicode](docs/chapters/ch10_00-overview.md) | 字符集、排序规则与 Unicode |
| [Chapter 11 Data Types](docs/chapters/ch11_00-overview.md) | 数据类型 |
| [Chapter 12 Functions and Operators](docs/chapters/ch12_00-overview.md) | 函数与操作符 |
| [Chapter 13 SQL Statements](docs/chapters/ch13_00-overview.md) | SQL 语句参考 |
| [Chapter 14 The InnoDB Storage Engine](docs/chapters/ch14_00-overview.md) | InnoDB 存储引擎 |
| [Chapter 15 Alternative Storage Engines](docs/chapters/ch15_00-overview.md) | 其他存储引擎 |
| [Chapter 16 Replication](docs/chapters/ch16_00-overview.md) | 主从复制（Replication） |
| [Chapter 17 Group Replication](docs/chapters/ch17_00-overview.md) | 组复制（Group Replication / MGR） |
| [Chapter 18 MySQL Shell](docs/chapters/ch18-mysql-shell.md) | MySQL Shell |
| [Chapter 19 Using MySQL as a Document Store](docs/chapters/ch19_00-overview.md) | 将 MySQL 用作文档存储 |
| [Chapter 20 InnoDB Cluster](docs/chapters/ch20-innodb-cluster.md) | InnoDB Cluster 集群 |
| [Chapter 21 MySQL NDB Cluster 7.5 and NDB Cluster 7.6](docs/chapters/ch21_00-overview.md) | MySQL NDB Cluster 7.5 / 7.6 集群 |
| [Chapter 22 Partitioning](docs/chapters/ch22_00-overview.md) | 分区表（Partitioning） |
| [Chapter 23 Stored Objects](docs/chapters/ch23_00-overview.md) | 存储对象（存储过程、函数、触发器、视图、事件） |
| [Chapter 24 INFORMATION_SCHEMA Tables](docs/chapters/ch24_00-overview.md) | INFORMATION_SCHEMA 系统表 |
| [Chapter 25 MySQL Performance Schema](docs/chapters/ch25_00-overview.md) | Performance Schema 性能监控 |
| [Chapter 26 MySQL sys Schema](docs/chapters/ch26_01-prerequisites-for-using-the-sys-schema.md) | sys Schema 诊断视图 |
| [Chapter 27 Connectors and APIs](docs/chapters/ch27-connectors-and-apis.md) | 连接器与开发接口（Connectors & APIs） |
| [Chapter 28 MySQL Enterprise Edition](docs/chapters/ch28-mysql-enterprise-edition.md) | MySQL 企业版特性 |
| [Chapter 29 MySQL Workbench](docs/chapters/ch29-mysql-workbench.md) | MySQL Workbench 图形化工具 |
| [Appendix A MySQL 5.7 Frequently Asked Questions](docs/chapters/appendix-a_01-mysql-5-7-faq-general.md) | 常见问题解答（FAQ） |
| [Appendix B Error Messages and Common Problems](docs/chapters/appendix-b_01-error-message-sources-and-elements.md) | 错误码、报错信息与常见问题排查 |
| [Appendix C Indexes](docs/chapters/appendix-c_01-index.md) | 主题与关键字索引 |
| [MySQL Glossary](docs/chapters/glossary.md) | MySQL 核心术语表 |

## 快速检索示例

```bash
# 检索核心系统变量说明
rg -n "innodb_flush_log_at_trx_commit" docs/chapters/

# 检索锁等待 / 死锁相关机制
rg -n "Lock wait timeout exceeded" docs/chapters/

# 检索主从复制或参数默认值
rg -n "sync_binlog" docs/chapters/
```

## 说明

本仓库文档内容依据 [MySQL 5.7 Reference Manual](https://dev.mysql.com/doc/refman/5.7/en/) 官方技术资料整理，仅用于技术查阅、学习与研发运维参考；版权归 Oracle Corporation 及其相关权利人所有。

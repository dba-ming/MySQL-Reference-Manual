# 3.2 Upgrade Paths

> Chapter: Chapter 3 Upgrading MySQL | Source PDF pages: 331–331

## 3.2 Upgrade Paths

• Upgrade from MySQL 5.7 to 8.0 is supported. However, upgrade is only supported between General
Availability (GA) releases. For MySQL 8.0, it is required that you upgrade from a MySQL 5.7 GA release
(5.7.9 or higher). Upgrades from non-GA releases of MySQL 5.7 are not supported.
• Upgrading to the latest release is recommended before upgrading to the next version. For example,
upgrade to the latest MySQL 5.7 release before upgrading to MySQL 8.0.
• Upgrade that skips versions is not supported. For example, upgrading directly from MySQL 5.6 to 8.0 is
not supported.
• Once a release series reaches General Availability (GA) status, upgrade within the release series (from
one GA version to another GA version) is supported. For example, upgrading from MySQL 8.0.x to 8.0.y
is supported. (Upgrade involving development-status non-GA releases is not supported.) Skipping a
release is also supported. For example, upgrading from MySQL 8.0.x to 8.0.z is supported. MySQL
8.0.11 is the first GA status release within the MySQL 8.0 release series.

## 3.3 Upgrade Best Practices

MySQL supports upgrading between minor versions (within an LTS series) and to the next major version
(across an LTS series). Upgrading provides the latest features, performance, and security fixes.
To prepare and help ensure that your upgrade to the latest MySQL release is successful, we recommend
the following best practices:
• Decide on Major or Minor Version for Upgrade
• Decide on Upgrade Type
• Review Supported Platforms
• Understand MySQL Server Changes
• Run Upgrade Checker and Fix Incompatibilities
• Run Applications in a Test Environment
• Benchmark Applications and Workload Performance
• Run Both MySQL Versions in Parallel
• Run Final Test Upgrade
• Check MySQL Backup
• Upgrade Production Server
• Enterprise Support
Decide on Major or Minor Version for Upgrade
The MySQL Release Model makes a distinction between LTS (Long Term Support) and Innovation
Releases. LTS releases have 8+ years of support and are meant for production use. Innovation Releases
provide users with the latest features and capabilities. Learn more about the MySQL Release Model.
Performing a minor version upgrade is straightforward while major version upgrades require strategic
planning and additional testing before the upgrade. This guide is especially useful for major version
upgrades.

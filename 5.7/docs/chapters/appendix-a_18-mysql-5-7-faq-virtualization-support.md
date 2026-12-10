# A.18 MySQL 5.7 FAQ: Virtualization Support

> Chapter: Appendix A MySQL 5.7 Frequently Asked Questions | Source PDF pages: 4542–4542

= 'Y'. Encryption support for general tablespaces was introduced in MySQL 8.0.13. Encryption
support for the mysql system tablespace is available as of MySQL 8.0.16.
A.17.16.Can the InnoDB data-at-rest feature store the master encryption key in an external device using the
PKSC11 interface?
Not at this time. Currently, the KMIP 1.1 protocol is supported with the keyring_okv plugin, which
is available with MySQL Enterprise Edition.

## A.18 MySQL 5.7 FAQ: Virtualization Support

A.18.1 Is MySQL supported on virtualized environments such as Oracle VM, VMWare, Docker,
Microsoft Hyper-V, or others? .............................................................................................. 4512
A.18.1.Is MySQL supported on virtualized environments such as Oracle VM, VMWare, Docker, Microsoft
Hyper-V, or others?
MySQL is supported on virtualized environments, but is certified only for Oracle VM. Contact Oracle
Support for more information.
Be aware of potential problems when using virtualization software. The usual ones are related to
performance, performance degradations, slowness, or unpredictability of disk, I/O, network, and
memory.

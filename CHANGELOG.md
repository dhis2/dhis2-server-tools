# Changelog

## [1.15.1](https://github.com/dhis2/dhis2-server-tools/compare/v1.15.0...v1.15.1) (2026-12-03)


### 🐛 Bug Fixes

* **instance:** give fontconfig a writable cache for Tomcat ([11cdd23](https://github.com/dhis2/dhis2-server-tools/commit/11cdd231f68cd92fa57078fce070931578cc900b))

## [1.15.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.14.0...v1.15.0) (2026-12-01)


### 🎉 New Features

* log rotation for DHIS2 logs and OpenResty proxy logs ([6c42259](https://github.com/dhis2/dhis2-server-tools/commit/6c4225930f1c966a9e3827037676fcf418944f87))

## [1.14.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.13.3...v1.14.0) (2026-11-30)


### 🎉 New Features

* **monitoring:** install Loki alongside Grafana/Prometheus ([e62a8d3](https://github.com/dhis2/dhis2-server-tools/commit/e62a8d30a9bd53ee0a728422c6ccb02931a7d13b))
* **proxy:** OpenResty http.d include; fix HTTPS redirect port ([2b31c4b](https://github.com/dhis2/dhis2-server-tools/commit/2b31c4ba827a2977400800420abf3583d48b993b))
* support Ubuntu 26.04 hosts for DHIS2 instances ([4f2f98b](https://github.com/dhis2/dhis2-server-tools/commit/4f2f98b9e78d422f280bcc16543b8d052edfed91))


### 🐛 Bug Fixes

* alerting handler name collision; support Ubuntu 26.04 instances ([258492d](https://github.com/dhis2/dhis2-server-tools/commit/258492dbba64e0f6bd3e9e9b4f98572d1daa9946))
* **alerting:** rename handlers that collided with the monitoring role ([8560287](https://github.com/dhis2/dhis2-server-tools/commit/8560287c7ade0d49b7ae2bc556bc98275990af0e))
* make handler names unique per role, add CI check ([58607a9](https://github.com/dhis2/dhis2-server-tools/commit/58607a9bd288877d779e147b8888fd9389972b1b))
* **monitoring:** wait for Grafana to listen before calling its API ([e1b7c13](https://github.com/dhis2/dhis2-server-tools/commit/e1b7c1319045571bd2bc25ddc34a07dacd0440cf))
* **monitoring:** wait for Grafana to listen before calling its API ([fa5ad54](https://github.com/dhis2/dhis2-server-tools/commit/fa5ad54241fddfafa4ad8f0068ec9c4eac91c4bf))
* notify the renamed create-instance proxy reload handlers ([96992cd](https://github.com/dhis2/dhis2-server-tools/commit/96992cdeb6a304f276aeb426e22ae667f9876018))
* **proxy:** use Ubuntu's nginx on 26.04 when the CPU lacks x86-64-v3 ([dedff38](https://github.com/dhis2/dhis2-server-tools/commit/dedff38f1f23756175a7426bca1803b6a984f829))
* reload proxy when custom TLS certificate or key changes ([0bf10d3](https://github.com/dhis2/dhis2-server-tools/commit/0bf10d334dd3e7e2fa5fc66252c91f5f39a9885d))
* unique handler names per role, nginx fallback on CPUs without x86-64-v3 ([b3c2a8a](https://github.com/dhis2/dhis2-server-tools/commit/b3c2a8a6f464a6a977206747c5b06b07ae8b786a))

## [1.13.3](https://github.com/dhis2/dhis2-server-tools/compare/v1.13.2...v1.13.3) (2026-11-03)


### 🐛 Bug Fixes

* **doris:** SSH-host hardening, tarball timeout, grub-pc pre-seed, pg_hba reload race ([ffea941](https://github.com/dhis2/dhis2-server-tools/commit/ffea94185fcd0cc396ef993e4d3741128788aa14))

## [1.13.2](https://github.com/dhis2/dhis2-server-tools/compare/v1.13.1...v1.13.2) (2026-10-12)


### 🐛 Bug Fixes

* **proxy:** use the arm64 OpenResty repository on aarch64 hosts ([cb7187c](https://github.com/dhis2/dhis2-server-tools/commit/cb7187c4e6697e92f5edf5bcbed882a4ef966d3d))
* **proxy:** use the arm64 OpenResty repository on aarch64 hosts ([030ad64](https://github.com/dhis2/dhis2-server-tools/commit/030ad64d3659719670983b260c202e459bf5b055))

## [1.13.1](https://github.com/dhis2/dhis2-server-tools/compare/v1.13.0...v1.13.1) (2026-09-30)


### 🐛 Bug Fixes

* rename alerting role's Restart Tomcat handler to avoid collision ([2f96dde](https://github.com/dhis2/dhis2-server-tools/commit/2f96dde5e615b9c5e7b8787b7d2669ead2c59e83))
* rename alerting role's Restart Tomcat handler to avoid collision ([ea4737f](https://github.com/dhis2/dhis2-server-tools/commit/ea4737fa7ce2fe88e58dcd466bbf312c39c73b2f))

## [1.13.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.12.0...v1.13.0) (2026-09-29)


### 🎉 New Features

* co-located Alertmanager alerting hub ([9e1b5b6](https://github.com/dhis2/dhis2-server-tools/commit/9e1b5b65640697c796d279755b35267456911ce5))


### 🐛 Bug Fixes

* dhis2-restoredb precheck target DB and idempotent container stop/start ([5c78c0b](https://github.com/dhis2/dhis2-server-tools/commit/5c78c0b754ac011d5aa6a23d806977f62e709b89))

## [1.12.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.11.0...v1.12.0) (2026-09-29)


### 🎉 New Features

* add Agent Skills for dhis2-server-tools workflows ([55fdd15](https://github.com/dhis2/dhis2-server-tools/commit/55fdd15eb69c2c7fc1594d5a7db22a6256ec7fe6))


### 🐛 Bug Fixes

* persist /opt/dhis2 and /opt/glowroot/data across OS-migration container rebuilds ([1b0d188](https://github.com/dhis2/dhis2-server-tools/commit/1b0d188a86800003863074ea4d82c16eb7d2f371))
* persist /opt/dhis2 and /opt/glowroot/data across OS-migration container rebuilds ([2a13d61](https://github.com/dhis2/dhis2-server-tools/commit/2a13d61d55676d5804582f310d8aeb515051e392))

## [1.11.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.10.0...v1.11.0) (2026-09-23)


### 🎉 New Features

* **monitoring:** add DHIS2 API Endpoint Performance dashboard to Grafana ([ed7440f](https://github.com/dhis2/dhis2-server-tools/commit/ed7440ff4d2743331f0efc34e425ac2cb6abd8bd))
* **monitoring:** add DHIS2 API Endpoint Performance dashboard to Grafana ([0397930](https://github.com/dhis2/dhis2-server-tools/commit/03979307e3fddf7d010424800edb9dd57cd3dd85))

## [1.10.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.9.1...v1.10.0) (2026-08-31)


### 🎉 New Features

* **doris:** add SSH-host support to the doris role ([3f859c2](https://github.com/dhis2/dhis2-server-tools/commit/3f859c222354efdf014e63df8d65e6f7699339f6))
* **doris:** SSH-host support, BE-alive-race fix, deploy.sh cleanup ([327e88c](https://github.com/dhis2/dhis2-server-tools/commit/327e88cc42e04950df0d17fbd5578b4c1e865c02))
* integrate Apache Doris provisioning into dhis2.yml ([9ef38dc](https://github.com/dhis2/dhis2-server-tools/commit/9ef38dca8f60267f6042a2c055625eca30452c3d))


### 🐛 Bug Fixes

* **deploy.sh:** stop unconditionally installing community.mysql ([20cfbcb](https://github.com/dhis2/dhis2-server-tools/commit/20cfbcbecc74508861daebd8eeb04e9d8f5ec7a4))
* **doris:** stop crashing fresh installs that don't use Doris ([ab4b857](https://github.com/dhis2/dhis2-server-tools/commit/ab4b8574aa6b6b75347ec616ffc8ea02703843b4))
* **doris:** stop crashing fresh installs that don't use Doris ([09ba2ae](https://github.com/dhis2/dhis2-server-tools/commit/09ba2ae9787a0580557022b9bd3e590edd4254f0))
* **doris:** wait for BE to report alive instead of a fixed 10s pause ([0c6c704](https://github.com/dhis2/dhis2-server-tools/commit/0c6c704ed496803dfcd6f4bc8c0fd5a4c2f26b63))

## [1.9.1](https://github.com/dhis2/dhis2-server-tools/compare/v1.9.0...v1.9.1) (2026-08-31)


### 🐛 Bug Fixes

* correct undefined 'item' in Doris JDBC driver tasks ([e70b302](https://github.com/dhis2/dhis2-server-tools/commit/e70b302836a282915da2577f72c5f14a35cbd47f))

## [1.9.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.8.1...v1.9.0) (2026-08-20)


### 🎉 New Features

* set server.base.url from inventory FQDN ([cabbe7a](https://github.com/dhis2/dhis2-server-tools/commit/cabbe7ae07bbb0856a03d72f3b7dee21ccba6246))
* set server.base.url from inventory FQDN ([ee3d4cd](https://github.com/dhis2/dhis2-server-tools/commit/ee3d4cd5f357e4df65e860c82a5b8dc2a25f5e13))

## [1.8.1](https://github.com/dhis2/dhis2-server-tools/compare/v1.8.0...v1.8.1) (2026-08-19)


### 🐛 Bug Fixes

* **backups:** stop world-readable pg dumps ([5d26068](https://github.com/dhis2/dhis2-server-tools/commit/5d2606830237823ed65e4e5867a7bad9fd6a8a07))
* **backups:** stop world-readable pg dumps ([61df4c9](https://github.com/dhis2/dhis2-server-tools/commit/61df4c9fbb72a39e632e6c798a15d2bd60af7835))

## [1.8.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.7.0...v1.8.0) (2026-07-16)


### 🎉 New Features

* add support for wireguard vpn ([29f517c](https://github.com/dhis2/dhis2-server-tools/commit/29f517c7c26841105df4c8675b97328f40539508))
* enhance instance configuration templates for Glowroot monitoring ([dc425a0](https://github.com/dhis2/dhis2-server-tools/commit/dc425a00eee44b20feb2bfb8594c0796fe77b45d))
* enhance WireGuard configuration with automatic key generation server-side ([4941c83](https://github.com/dhis2/dhis2-server-tools/commit/4941c83a2cbe77eafa57209da67b6fb383e9b0b6))
* enhance WireGuard deployment with new playbooks and lockdown features ([13adeea](https://github.com/dhis2/dhis2-server-tools/commit/13adeea27979a9c0eff30a75eb9f1b32b5af4dbd))
* enhance WireGuard integration and service configurations ([717a798](https://github.com/dhis2/dhis2-server-tools/commit/717a79861ffddbabb835f0e2a1d1f20436e0b771))
* enhance WireGuard role with new hub and peer configurations ([d3e5613](https://github.com/dhis2/dhis2-server-tools/commit/d3e56134065e4a1efe6621a2180e26539912a357))
* enhance WireGuard role with validation and improved configuration ([9a61baf](https://github.com/dhis2/dhis2-server-tools/commit/9a61baf33561443523e97dbc1dc5c6790d1e1081))


### 🐛 Bug Fixes

* correct WireGuard peer connection and postgres lockdown on LXD ([c03b779](https://github.com/dhis2/dhis2-server-tools/commit/c03b77971096f3c4f7a021bca73abd1d503c9119))
* improve WireGuard deployment tasks and connection handling ([68637f7](https://github.com/dhis2/dhis2-server-tools/commit/68637f72a3ae4f3a944d08eac8418e2e953fc7be))
* update PostgreSQL VPN access configuration to require SSL ([8335973](https://github.com/dhis2/dhis2-server-tools/commit/8335973c844863361e2d77ffa3076479ac1d5d7a))
* update SCP command in WireGuard server configuration ([2a085f8](https://github.com/dhis2/dhis2-server-tools/commit/2a085f8f71e8cc8f5e5ff856b77933c157f774c6))


### 📚 Documentation

* add WireGuard documentation ([8062bef](https://github.com/dhis2/dhis2-server-tools/commit/8062bef578dd903c583f908e126ade4cdfa0ccc1))
* update WireGuard VPN guide ([1af9426](https://github.com/dhis2/dhis2-server-tools/commit/1af942677a90168bf8f86d0717297461a42d052c))

## [1.7.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.6.1...v1.7.0) (2026-04-02)


### 🎉 New Features

* support auto-upgrading DHIS2 to 2.42 ([#81](https://github.com/dhis2/dhis2-server-tools/issues/81)) ([3e9ecad](https://github.com/dhis2/dhis2-server-tools/commit/3e9ecaddf202fc553d818b552ecfcace9d3551c0))


### 🐛 Bug Fixes

* add NAT output rules to enable traffic from server looped to proxy container ([3e9ecad](https://github.com/dhis2/dhis2-server-tools/commit/3e9ecaddf202fc553d818b552ecfcace9d3551c0))
* flush lingering iptables NAT rules on UFW restart ([3e9ecad](https://github.com/dhis2/dhis2-server-tools/commit/3e9ecaddf202fc553d818b552ecfcace9d3551c0))
* replace deprecated apt_key and get_url with curl for signing keys ([3e9ecad](https://github.com/dhis2/dhis2-server-tools/commit/3e9ecaddf202fc553d818b552ecfcace9d3551c0))

## [1.6.1](https://github.com/dhis2/dhis2-server-tools/compare/v1.6.0...v1.6.1) (2026-03-26)


### 🐛 Bug Fixes

* backup full /opt/dhis2/ directory instead of /opt/dhis2/files/ only ([#78](https://github.com/dhis2/dhis2-server-tools/issues/78)) ([19ee0ff](https://github.com/dhis2/dhis2-server-tools/commit/19ee0ff288e326bb36f92178d33f181100ad7886))
* enable http2 on nginx ssl virtual hosts ([19ee0ff](https://github.com/dhis2/dhis2-server-tools/commit/19ee0ff288e326bb36f92178d33f181100ad7886))

## [1.6.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.5.0...v1.6.0) (2026-03-24)


### 🎉 New Features

* add external_hosts filter and lxd-host-ip-detect task ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))
* add restic + rsync file system backups with SSH keypair and cron ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))
* auto-detect lxd_host_ip for external hosts and use in pg_hba, firewall, and munin rules ([#76](https://github.com/dhis2/dhis2-server-tools/issues/76)) ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))
* extract stop-other-proxies.yml with all_proxies list ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))


### 🐛 Bug Fixes

* basic auth file permissions for official nginx (non www-data worker) ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))
* reference lxd_host_ip from database host, not instance containers ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))
* replace UFW NAT blockinfile with LXD network forwards; clean up stale rules ([854ddba](https://github.com/dhis2/dhis2-server-tools/commit/854ddba917ccdda05d57fab29e382d5c7bb01ca6))

## [1.5.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.4.0...v1.5.0) (2026-03-04)


### 🎉 New Features

* add .pgpass template and auto-provisioning of backup_user with SUPERUSER ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* add change_proxy.sh and create_instance.sh helper scripts ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* add incus_container.py module and module_utils ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* auto-generate backup_user_password via Ansible password lookup ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* glowroot auto-update using latest GitHub release API ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* support for nginx proxy protocol ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* upgrade nginx ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))


### 🐛 Bug Fixes

* add force: false to server.xml copy to preserve customized Tomcat connector config ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* add notify Reload Postgres to pg_hba.conf task in backups role ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* auto-detect tomcat version (tomcat9/tomcat10) in dhis2-logview ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* dhis2-deploy-war detect tomcat version automatically ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* remove globals backup (pg_dumpall -g) redundant when Ansible manages roles ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* replace community.general.postgresql_* with community.postgresql.* across all roles ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* switch backup.yml from include_tasks to include_role to fix template resolution ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* switch letsencrypt certbot to use --pre-hook instead of inline systemctl stop ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))
* switch WAR download from get_url to wget to bypass Python 3.12 incompatibility with Ansible's CustomHTTPSConnection (cert_file attribute removed in ssl module) ([8753e6e](https://github.com/dhis2/dhis2-server-tools/commit/8753e6e2d42a65cabed09bd3678f9de23f0ad52e))

## [1.4.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.3.0...v1.4.0) (2026-02-10)


### 🎉 New Features

* support for nginx proxy protocol ([2d2c6da](https://github.com/dhis2/dhis2-server-tools/commit/2d2c6da1b543afb49d34a91d8f52fef1d2f524bb))
* upgrade nginx ([2d2c6da](https://github.com/dhis2/dhis2-server-tools/commit/2d2c6da1b543afb49d34a91d8f52fef1d2f524bb))


### 🐛 Bug Fixes

* dhis2-deploy-war detect tomcat version automatically ([2d2c6da](https://github.com/dhis2/dhis2-server-tools/commit/2d2c6da1b543afb49d34a91d8f52fef1d2f524bb))

## [1.3.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.2.0...v1.3.0) (2026-01-28)


### 🎉 New Features

* add backups role, Apache Doris support, and deploy.sh improvements ([0cfa14b](https://github.com/dhis2/dhis2-server-tools/commit/0cfa14bbb036e45c37f31c91ed16308a5f8f5862))


### 🐛 Bug Fixes

* optimized deploy.sh ([#69](https://github.com/dhis2/dhis2-server-tools/issues/69)) ([abfd676](https://github.com/dhis2/dhis2-server-tools/commit/abfd6760d2421e56343494b8ceb8089f4e84ab04))
* proxy configuration for apache2 and nginx ([0cfa14b](https://github.com/dhis2/dhis2-server-tools/commit/0cfa14bbb036e45c37f31c91ed16308a5f8f5862))

## [1.2.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.1.0...v1.2.0) (2026-01-19)


### 🎉 New Features

* add linting, security scanning, and testing ([d8968f7](https://github.com/dhis2/dhis2-server-tools/commit/d8968f7635fb3931ac155404cb64349c54cb4cf4))
* Added distributed install from a laptop, ([225b6b2](https://github.com/dhis2/dhis2-server-tools/commit/225b6b25c046bcacbabe62a9cc04417017767afe))
* Adding posgresql.json grafana dashboards ([5770707](https://github.com/dhis2/dhis2-server-tools/commit/5770707cc29f6620c9f825004edca9c4225ef90e))
* Allowed grafana access with ip address ([f3b0049](https://github.com/dhis2/dhis2-server-tools/commit/f3b0049396a41f246c466d34d172dd5427c9ea34))
* ansible install script ([6a18b1f](https://github.com/dhis2/dhis2-server-tools/commit/6a18b1f5a7fcf4cefed86a6aae30a595e9faba05))
* apache doris deploy playbook ([b13ddf1](https://github.com/dhis2/dhis2-server-tools/commit/b13ddf1bcebb1571234677ff728046a81f9ec645))
* Apache Doris deploy playbook ([b13ddf1](https://github.com/dhis2/dhis2-server-tools/commit/b13ddf1bcebb1571234677ff728046a81f9ec645))
* continured developentmt on delete instance playbook ([0b66c79](https://github.com/dhis2/dhis2-server-tools/commit/0b66c7964ff021823504a599a63d40ff58cbbfe2))
* Custom port for http and https ([15a310e](https://github.com/dhis2/dhis2-server-tools/commit/15a310ef4c595e2dcb396ce0aacf5781d7edcd96))
* Delete instance playbook | Added support for deleting hosts ([845dc86](https://github.com/dhis2/dhis2-server-tools/commit/845dc86b0e2e813e659a4696c2de9d76c66df745))
* Delete instance playbook working for apache2 proxy ([2f623ab](https://github.com/dhis2/dhis2-server-tools/commit/2f623aba5e3c849fd6a40ebe7be9ba204aa397ba))
* Delete instance working on nginx, site.j2 ([2f623ab](https://github.com/dhis2/dhis2-server-tools/commit/2f623aba5e3c849fd6a40ebe7be9ba204aa397ba))
* dhis2 config for apache doris ([ab29186](https://github.com/dhis2/dhis2-server-tools/commit/ab29186aa18ee121217ab84830ea0898af74e143))
* dhis2.conf support for apache doris ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* Enable Delete instance playbook delete proxy include line for nginx ([845dc86](https://github.com/dhis2/dhis2-server-tools/commit/845dc86b0e2e813e659a4696c2de9d76c66df745))
* Enforing hostssl in pg_hba.conf ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* fix permissions for generated backup files with umask ([15a310e](https://github.com/dhis2/dhis2-server-tools/commit/15a310ef4c595e2dcb396ce0aacf5781d7edcd96))
* Grafana location configs on apache2 ([b13ddf1](https://github.com/dhis2/dhis2-server-tools/commit/b13ddf1bcebb1571234677ff728046a81f9ec645))
* Grafana/Prometheus monitoring support ([#60](https://github.com/dhis2/dhis2-server-tools/issues/60)) ([15a310e](https://github.com/dhis2/dhis2-server-tools/commit/15a310ef4c595e2dcb396ce0aacf5781d7edcd96))
* Implement nginx perf log ([ae403cd](https://github.com/dhis2/dhis2-server-tools/commit/ae403cdbb1ec958cb886ae65b51c4023faed165b))
* Implement Nginx perf logging ([f0e04b1](https://github.com/dhis2/dhis2-server-tools/commit/f0e04b1aa33ce0ef5a46105a63cfe5d6f7513149))
* Implement Nginx perf logging ([bd8c08a](https://github.com/dhis2/dhis2-server-tools/commit/bd8c08ae4454b9063221d9a0a13e7d9d4f3bf638))
* Optimize_LXD_for_production_setups ([08991ca](https://github.com/dhis2/dhis2-server-tools/commit/08991ca2077d1d1a5165f474f84179192a564cf0))
* prometheus/grafana firewall configs ([d14562f](https://github.com/dhis2/dhis2-server-tools/commit/d14562f54738b6bc5dcd6784371cb9fadf523cc5))
* prometheus/grafana monitoring ([ac7f387](https://github.com/dhis2/dhis2-server-tools/commit/ac7f3878b111e753ba91d694db582857ec4bd82e))
* support for static configuration files ([15a310e](https://github.com/dhis2/dhis2-server-tools/commit/15a310ef4c595e2dcb396ce0aacf5781d7edcd96))
* Validate `dhis2_version` input ([eab476b](https://github.com/dhis2/dhis2-server-tools/commit/eab476b1137af14a5f574059057106b7d0cbad2d))
* Validate `dhis2_version` input ([e8a155b](https://github.com/dhis2/dhis2-server-tools/commit/e8a155bb42dc117e00c06de39ec690c0f8b43816))
* Validate `dhis2_version` input ([3419473](https://github.com/dhis2/dhis2-server-tools/commit/34194739cfd6f291e9dfe1251649848da6959de2))
* Validate `dhis2_version` input ([9ddb05a](https://github.com/dhis2/dhis2-server-tools/commit/9ddb05a85eab07329543661741508b518dc212e7))


### 🐛 Bug Fixes

* add roles/backups/files/ssh/dhis2-restoredb script ([466796b](https://github.com/dhis2/dhis2-server-tools/commit/466796bfb6d9e91dd6d4451a7cbdb7e90e67a1dc))
* added sshpass needed in case of password auth to the managed hosts ([cfaaed0](https://github.com/dhis2/dhis2-server-tools/commit/cfaaed03920c80eb8a77388a9652f3d698fb15dc))
* broken instance DB server configuration, ([d52751b](https://github.com/dhis2/dhis2-server-tools/commit/d52751bce0803b119af9075ed9f3bdd7db6897c0))
* configuring postgresql firewall for apache doris connect ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* configuring postgresql pg_hba.conf for apache doris connect ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* distributed install OS checking ([5ed54a6](https://github.com/dhis2/dhis2-server-tools/commit/5ed54a6354c1906309feb65d6418883fe86c183c))
* Distributed install restoredb script ([5ed54a6](https://github.com/dhis2/dhis2-server-tools/commit/5ed54a6354c1906309feb65d6418883fe86c183c))
* ensure db_password files are owned by user running playbook ([fc7e799](https://github.com/dhis2/dhis2-server-tools/commit/fc7e799f8d3b8efb94b0bbd61dacb91778ce84b7))
* ensure dhis2.war push from the file system works ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* ensure munin agent is listening on host lxd ip, not 0.0.0.0 ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* Fix breaking changes for ansible 2.19 ([e373d7f](https://github.com/dhis2/dhis2-server-tools/commit/e373d7f3e631c26bc9a82c2dc7f652c1eb894b39))
* handle d-bus not ready error after LXD container creation ([b5b09fe](https://github.com/dhis2/dhis2-server-tools/commit/b5b09fe206b040ec5431afb8df8b5c2cfffa4524))
* include new host in munin server hosts when targeting create-instance tag ([845dc86](https://github.com/dhis2/dhis2-server-tools/commit/845dc86b0e2e813e659a4696c2de9d76c66df745))
* issues related to distributed install ([f7555fb](https://github.com/dhis2/dhis2-server-tools/commit/f7555fbca76b2bf795106c034090306ba5365bf5))
* Open port 8080 on DHIS2 instances, access from Prometheus/Grafana ([ffa4ce2](https://github.com/dhis2/dhis2-server-tools/commit/ffa4ce23cc8e0542fe474600de309a06792f2ae7))
* postgres_exporter unable to connect to the database ([7c89dbf](https://github.com/dhis2/dhis2-server-tools/commit/7c89dbf7d2746bffdb5e6eb9c9291547622da3df))
* remove antsibull changelog job ([#50](https://github.com/dhis2/dhis2-server-tools/issues/50)) ([d37db60](https://github.com/dhis2/dhis2-server-tools/commit/d37db60497e70c897296e1f1d548480c2a9d0160))
* remove apache_doris config parameter on inventory_hosts template ([0d12abf](https://github.com/dhis2/dhis2-server-tools/commit/0d12abf7001a23be8592c9310b4c2bd1ded990b6))
* Selecting the right apache_doris_host from hostvars ([7d70ebd](https://github.com/dhis2/dhis2-server-tools/commit/7d70ebd0094525b105936839cdc9fd931622dfbb))
* Set correct path for apache2 config ([0b66c79](https://github.com/dhis2/dhis2-server-tools/commit/0b66c7964ff021823504a599a63d40ff58cbbfe2))
* setting the JAVA_HOME based on the OS Architecture ([479211f](https://github.com/dhis2/dhis2-server-tools/commit/479211fe0065a5e1371c215a812d2eb677fd7833))
* setting the right name for nginx static conf ([95a26e6](https://github.com/dhis2/dhis2-server-tools/commit/95a26e62dc957f67ee4b077a47707ec22c3a1897))


### 📚 Documentation

* Adden doumentation onpostgreSQL and Proxy custom configs ([2701c25](https://github.com/dhis2/dhis2-server-tools/commit/2701c258808d228c678a0a67c953b66328eb141b))
* Custom Support for custom configs, PostgreSQL Apache2 and nginx ([ac7f387](https://github.com/dhis2/dhis2-server-tools/commit/ac7f3878b111e753ba91d694db582857ec4bd82e))

## [1.1.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.0.0...v1.1.0) (2025-02-19)


### Features

* Add support for selecting minor versions ([#43](https://github.com/dhis2/dhis2-server-tools/issues/43)) ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Begin support for Java version selection in DHIS2 2.42 ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Start separating playbooks (SSL config, instance creation, etc.) ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Validate `dhis2_version` input ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))


### Bug Fixes

* Correct timezone settings for host and LXD containers ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Ignore `*.template` and `__pycache__/` files ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))

## [1.0.0](https://github.com/dhis2/dhis2-server-tools/compare/v1.0.0...v1.0.0) (2025-02-19)


### Features

* Add support for selecting minor versions ([#43](https://github.com/dhis2/dhis2-server-tools/issues/43)) ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Begin support for Java version selection in DHIS2 2.42 ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Start separating playbooks (SSL config, instance creation, etc.) ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Validate `dhis2_version` input ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))


### Bug Fixes

* Correct timezone settings for host and LXD containers ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))
* Ignore `*.template` and `__pycache__/` files ([38faeab](https://github.com/dhis2/dhis2-server-tools/commit/38faeab50ebaa993208cad264b627bd75af6730a))

## 1.0.0 (2025-02-13)


### Features

* Add suppor for dynamically setting java_version, tomcat_version ([8ed453e](https://github.com/dhis2/dhis2-server-tools/commit/8ed453e05bced638fea84be1a5e472b89a965810))
* add support for custom munin_base_path configuration ([6175ede](https://github.com/dhis2/dhis2-server-tools/commit/6175ede7a0967225e88ca1c62f5396faa6863423))
* Added munin_base path on apache3 proxy, custom dynamic inventory ([d0c158e](https://github.com/dhis2/dhis2-server-tools/commit/d0c158eab83f2a47b996313c544631569d40d546))
* Added support for multiple domains ([59df778](https://github.com/dhis2/dhis2-server-tools/commit/59df778eb51acff11cbdd608182e5520332f01ca))
* Added support for nginx, apache2 tomcat9  munin monitoring. ([1672d8e](https://github.com/dhis2/dhis2-server-tools/commit/1672d8eecb512abb6f7ad7f9bcff79a2321d2f58))
* adding host_vars templates | securing_munin ([7658eeb](https://github.com/dhis2/dhis2-server-tools/commit/7658eeb4e08b19b1d83230f7b858529c3a94f7c5))
* backups, variables refactor, securing glowroot and munin ([55378a8](https://github.com/dhis2/dhis2-server-tools/commit/55378a8fb856e87bfff2b1de035275c84adf2573))
* Enable upgrades manually ([ec96441](https://github.com/dhis2/dhis2-server-tools/commit/ec964415d26823abdf88fb2dd2f000e70ba19066))
* Introducing Tags ([0ec7ca6](https://github.com/dhis2/dhis2-server-tools/commit/0ec7ca66f8c8f8edd023f6efdbfa65d7e69d94a7))
* Minor refactoring, fix glowroot logins ([986847e](https://github.com/dhis2/dhis2-server-tools/commit/986847ea9242a4845b8d9942931d99c02bdce579))


### Bug Fixes

* made glowroot tasks idempontent ([8ed453e](https://github.com/dhis2/dhis2-server-tools/commit/8ed453e05bced638fea84be1a5e472b89a965810))
* **release:** add --is-collection yes to antsibull-changelog ([aed9a41](https://github.com/dhis2/dhis2-server-tools/commit/aed9a4130594b4894881ba880110f5e4655d4626))
* **release:** remove duplicate --is-collection ([#39](https://github.com/dhis2/dhis2-server-tools/issues/39)) ([cb95f86](https://github.com/dhis2/dhis2-server-tools/commit/cb95f86db6446a08efb8e9ceaa58b9c3e496bfcb))
* Support dhis2 version  2.40 ([b90659f](https://github.com/dhis2/dhis2-server-tools/commit/b90659fcf1dfefaf24983cd5c1e493d5b5274594))
* tighten up glowroot permissions ([3134f83](https://github.com/dhis2/dhis2-server-tools/commit/3134f835e3a4446b3bc2b96bcff4f30c5aeac7e7))

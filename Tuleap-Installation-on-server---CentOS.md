# System Requirements
1. Fully Dedicated Server (Virtualized | Physical).
2. Linux x86_64 systems:CentOS or RedHat 7.x is the recommended platform.
3. You must disable SELinux prior to the install.

# Installations
* Install EPEL You will need EPEL for some dependencies.

`yum install -y epel-release`

* Install the Software Collections repositories.

`yum install centos-release-scl`

* Install remi-safe repository (needed for PHP dependencies)

`yum install https://rpms.remirepo.net/enterprise/remi-release-7.rpm`

* Install Tuleap repositories Create a /etc/yum.repos.d/Tuleap.repo with this content:

> [Tuleap] \
name=Tuleap \
baseurl=https://ci.tuleap.net/yum/tuleap/rhel/7/dev/$basearch \
enabled=1 \
gpgcheck=1 \
gpgkey=https://ci.tuleap.net/yum/tuleap/gpg.key \

* Install Tuleap by running the following command:

> yum install -y \
   rh-mysql57-mysql-server \
   tuleap \
   tuleap-plugin-agiledashboard \
   tuleap-plugin-graphontrackers \
   tuleap-theme-burningparrot \
   tuleap-theme-flamingparrot \
   tuleap-plugin-git \
   tuleap-plugin-pullrequest

* Configure the database

> Ensure that /etc/opt/rh/rh-mysql57/my.cnf.d/rh-mysql57-mysql-server.cnf contains sql \ mode=NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION in section [mysqld]

#
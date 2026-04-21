# 安装指南

## 环境要求

**客户端硬件要求**

| 项目    | 规格                        |
|-------|---------------------------|
| CPU型号 | 鲲鹏920 7260处理器             |
| 核心数   | 2 * 64                    |
| 主频    | 2600MHz                   |
| 内存大小  | 16 * 16 GB                |
| 内存频率  | 2933MHz                   |
| 网卡    | Mellanox 100GE ConnectX-6 |

**服务端硬件要求**

| 项目       | 规格                           |
|----------|------------------------------|
| CPU型号    | 鲲鹏920 7260处理器                |
| 核心数      | 2 * 64                       |
| 主频       | 2600MHz                      |
| 内存大小     | 32 * 16 GB                   |
| 内存频率     | 2933MHz                      |
| 网卡       | Mellanox 100GE ConnectX-6    |
| NVMe SSD | 8 * ES3000 V5 3.2TB NVMe SSD |

**软件要求**

| 项目                  | 版本                      | 获取地址                                                                                                                                     |
|---------------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| 操作系统                | openEuler 22.03 LTS SP4 | [下载链接](https://mirrors.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso) |
| rust                | 1.85.0                  | [下载链接](https://static.rust-lang.org/dist/rust-1.85.0-aarch64-unknown-linux-gnu.tar.xz)                                                   |
| FoundationDB Client | 7.3.63                  | [下载链接](https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-clients-7.3.63-1.el9.aarch64.rpm)                     |
| FoundationDB Server | 7.3.63                  | [下载链接](https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-server-7.3.63-1.el9.aarch64.rpm)                      |
| 毕昇编译器               | 4.2.0                   | [下载链接](https://mirrors.huaweicloud.com/kunpeng/archive/compiler/bisheng_compiler/BiShengCompiler-4.2.0-aarch64-linux.tar.gz)             |
| Libfuse             | 3.16.1                  | [下载链接](https://github.com/libfuse/libfuse/releases/download/fuse-3.16.1/fuse-3.16.1.tar.gz)                                              |

**节点信息**

| 节点          | IP地址          | 内存    | 固态硬盘      | RDMA网卡           | 操作系统                    |
|-------------|---------------|-------|-----------|------------------|-------------------------|
| meta        | 192.168.65.10 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| fuseclient1 | 192.168.65.11 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| fuseclient2 | 192.168.65.12 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| fuseclient3 | 192.168.65.13 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| storage1    | 192.168.65.14 | 512GB | 3.2TB * 8 | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| storage2    | 192.168.65.15 | 512GB | 3.2TB * 8 | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| storage3    | 192.168.65.16 | 512GB | 3.2TB * 8 | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |

## 环境准备

### 关闭防火墙与设置SELinux模式

> **说明：**
>
> - 在所有节点进行该操作。
> - 仅在可信内网或离线测试环境中关闭防火墙，生产环境必须启用防火墙，并精确放行所需端口。
> - 禁用SELinux将导致系统强制访问控制（MAC）机制失效，建议仅在测试环境中禁用SELinux。
> - 生产环境应保持enforcing模式，并通过audit2allow工具生成适配业务的自定义策略。

1. 关闭防火墙。

   ```shell
   systemctl stop firewalld 
   systemctl disable firewalld
   systemctl status firewalld
   ```
    
    ![img.png](pictures/installation_guide_1.png)

2. 设置SELinux为permissive模式。

   1. 打开“/etc/selinux/config”文件。
      
      ```shell
      vi /etc/selinux/config  
      ```
      
   2. 按“i”进入编辑模式，在文件中修改如下内容。

      ```ini
      SELINUX=permissive
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

      ![img.png](pictures/installation_guide_2.png)

   4. 重启服务器，使配置生效。

### 修改hostname与设置hosts

> **说明：**
> 
> 在所有节点执行该操作。

1. 根据集群环境规划，按照名称对每个节点进行对应的设置，例如将Meta节点名称修改为如下所示。

   ```shell
   hostnamectl --static set-hostname meta
   ```
   
2. 将Meta对应的IP地址填入每个节点的“/etc/hosts”。
   
      1. 打开“/etc/hosts”文件。
    
         ```shell
         vi /etc/hosts
         ```     

      2. 按“i”进入编辑模式，在文件中填入以下信息。

         ```txt
         192.168.65.10 meta
         ```     

      3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

### 集群时间同步

> **说明：**
>
> 在所有节点执行该操作。

1. 安装NTP与ntpdate工具。

   ```shell
   yum install -y ntp ntpdate
   ```

2. 在所有节点备份旧配置。

   ```shell
   cd /etc && mv ntp.conf ntp.conf.bak
   ```

3. 在Meta节点编辑NTP配置文件。

   1. 打开NTP配置文件。

      ```shell
      vi /etc/ntp.conf
      ```

   2. 按“i”进入编辑模式，参考如下信息编辑配置文件。

      ```txt
      restrict 127.0.0.1 
      restrict ::1
      restrict 192.168.65.10 mask 255.255.255.0
      server 127.127.1.0
      fudge 127.127.1.0 stratum 8
      # Hosts on local network are less restricted.
      restrict 192.168.65.10 mask 255.255.255.0 nomodify notrap  
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。
   
4. 在Meta节点开启NTPD服务。

   ```shell
   systemctl start ntpd 
   systemctl enable ntpd
   systemctl status ntpd
   ```
   
   ![img.png](pictures/installation_guide_3.png)

5. 在除Meta外的节点编辑NTP配置文件。

   1. 打开NTP配置文件。

      ```shell
      vi /etc/ntp.conf
      ```

   2. 按“i”进入编辑模式，在配置文件中添加Meta节点IP地址。

      ```txt
      server 192.168.65.10 
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。
   4. 在除Meta的所有节点强制同步server时间。

      ```shell
      ntpdate meta 
      ```

   5. 在除Meta外的所有节点写入硬件时钟，避免重启后失效。

      ```shell
      hwclock -w
      ```

   6. 安装并启动crontab工具。

      ```shell
      yum install -y crontabs 
      chkconfig crond on
      systemctl start crond
      crontab -e
      ```

   7. 每隔10分钟与Meta节点同步一次时间。

      ```shell
      */10 * * * * /usr/sbin/ntpdate 192.168.65.10
      ```
      
## 构建编译环境

### 安装编译所需的依赖

```shell
yum install cmake libuv-devel lz4-devel xz-devel double-conversion-devel \
            libdwarf libdwarf-devel libunwind libunwind-devel libaio-devel \
            gflags-devel glog glog-devel gtest-devel gmock-devel gperftools-devel \
            gperftools openssl-devel gcc gcc-c++ boost* libatomic autoconf libevent-devel \
            libibverbs libibverbs-devel cargo numactl-devel lld gperftools-devel gperftools \
            double-conversion libibverbs rsync gperftools-libs glibc-devel python3-devel \
            meson vim jemalloc -y 
```

### 安装Rust

```shell
cd /home
wget https://static.rust-lang.org/dist/rust-1.85.0-aarch64-unknown-linux-gnu.tar.xz 
tar -xvf rust-1.85.0-aarch64-unknown-linux-gnu.tar.xz 
cd rust-1.85.0-aarch64-unknown-linux-gnu 
sh install.sh
```

### 安装FoundationDB

```shell
wget https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-clients-7.3.63-1.el9.aarch64.rpm 
wget https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-server-7.3.63-1.el9.aarch64.rpm 
rpm -ivh foundationdb-clients-7.3.63-1.el9.aarch64.rpm 
rpm -ivh foundationdb-server-7.3.63-1.el9.aarch64.rpm
```

### 安装毕昇编译器

1. 获取安装包并解压。

   ```shell
   cd /home 
   wget https://mirrors.huaweicloud.com/kunpeng/archive/compiler/bisheng_compiler/BiShengCompiler-4.2.0-aarch64-linux.tar.gz
   tar -xvf BiShengCompiler-4.2.0-aarch64-linux.tar.gz
   ```

2. 配置临时环境变量。

   ```shell
   export PATH=/home/BiShengCompiler-4.2.0-aarch64-linux/bin:$PATH
   ```

3. 查看编译器版本。

   ```shell
   clang -v 
   ```
   
   回显如下：

   ```txt
   BiSheng Enterprise 4.2.0.B009 clang version 17.0.6 (958fd14d28f0) 
   Target: aarch64-unknown-linux-gnu
   Thread model: posix InstalledDir: /home/BiShengCompiler-4.2.0-aarch64-linux/bin
   Found candidate GCC installation: /usr/lib/gcc/aarch64-linux-gnu/10.3.1
   Selected GCC installation: /usr/lib/gcc/aarch64-linux-gnu/10.3.1
   Candidate multilib: .;@m64
   Selected multilib: .;@m64
   ```
   
### 安装Libfuse

1. 下载Libfuse。

   ```shell
   cd /home 
   wget https://github.com/libfuse/libfuse/releases/download/fuse-3.16.1/fuse-3.16.1.tar.gz
   ```

2. 解压并安装Libfuse包。

   ```shell
   tar -vzxf fuse-3.16.1.tar.gz 
   cd fuse-3.16.1
   mkdir build
   cd build
   yum install -y meson
   meson setup ..
   ninja
   ninja install
   ```
   
## 获取源码及编译

1. 设置库路径。

   ```shell
   export LD_LIBRARY_PATH=/usr/local/lib64:/usr/local/lib:/usr/local:/usr/lib:/usr/lib64:$LD_LIBRARY_PATH
   ```

2. 下载并编译3FS。

   ```shell
   cd /home 
   git clone https://github.com/deepseek-ai/3fs
   cd 3fs
   git checkout 497941599c2ed7cefe2878b5c35dbd18f25a0415
   git submodule update --init --recursive
   ./patches/apply.sh
   ```

3. 参见软件要求下载补丁到3FS的根目录，合入适配补丁到3FS。

   ```shell
   cd /home
   wget https://gitcode.com/boostkit/3FS/blob/master/openeuler_3fs.patch
   wget https://gitcode.com/boostkit/3FS/blob/master/openeuler_3fs_folly.patch
   cd 3fs
   patch -p1 < /home/openeuler_3fs.patch
   cd third_party/folly
   patch -p1 < /home/openeuler_3fs_folly.patch
   ```

   正确合入补丁如下所示。

   ![img.png](pictures/installation_guide_8.png)

4. 编译3FS。

   ```shell
   cd /home/3fs
   cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
   cmake --build build -j
   ```

5. 检查编译结果。

   ```shell
   cd build/bin 
   ls
   ```
   
   ![img.png](pictures/installation_guide_9.png)

6. 编译USRBIO工具，用于后续原生客户端的fio测试。

   1. 拉取fio的代码，进行编译。

      ```shell
      cd /home
      git clone https://github.com/axboe/fio.git
      cd fio
      ./configure
      make
      make install
      ```

   2. 进入“3fs/benchmarks/fio_usrbio”目录下，进行编译。

   ```shell
   cd /home/3fs/benchmarks/fio_usrbio
   make HF3FS_LIB_DIR=${HF3FS_LIB_DIR} HF3FS_INCLUDE_DIR=${HF3FS_INCLUDE_DIR} FIO_SRC_DIR=${FIO_SRC_DIR}
   ```

   其中，涉及路径参数如下：
   - 命令中的${ }里的路径需要根据实际情况替换为具体的路径，例如HF3FS_LIB_DIR=/home/3fs/build/src/lib/api HF3FS_INCLUDE_DIR=/home/3fs/src/lib/api FIO_SRC_DIR=/home/fio
   - HF3FS_LIB_DIR默认路径在“/home/3fs/build/src/lib/api”。
   - HF3FS_INCLUDE_DIR默认路径在“/home/3fs/src/lib/api”。
   - FIO_SRC_DIR默认路径在“fio”主目录（包含config-host.h文件），如"/home/fio"。

编译完成后，最终在“/home/3fs/benchmarks/fio_usrbio”目录下出现hf3fs_usrbio.so文件。

## 部署3FS

### 安装ClickHouse

1. 获取安装包并进行安装。

   ```shell
   cd /home
   curl -k https://clickhouse.com/ | sh
   sudo ./clickhouse install
   ```

2. 出现Allow server to accept connections from the network (default is localhost only), [y/N]，选择“y”，按“Enter”键进入下一步。

3. 安装完成时按照提示输入密码后，按“Enter”键确认即可。在本文中，以clickhouse123作为密码示例。

4. 修改ClickHouse默认端口。

   ```shell
   chmod 660 /etc/clickhouse-server/config.xml
   vim /etc/clickhouse-server/config.xml
   ```
5. 定位到<tcp_port>标签，将端口号修改为9123。
   
   ```txt
   ... 
   <tcp_port>9123</tcp_port>
   ...
   ```

6. 启动ClickHouse。
   
   ```shell
   clickhouse start
   ```

7. 创建Metric table。

   ```shell
   clickhouse-client --port 9123 --password 'clickhouse123' -n  < /home/3fs/deploy/sql/3fs-monitor.sql
   ```

### 更新FoundationDB配置

1. 修改foundationdb.conf文件。

   1. 打开“/etc/foundationdb/foundationdb.conf”文件。

      ```shell
      vim /etc/foundationdb/foundationdb.conf
      ```
   2. 按“i”进入编辑模式，定位到[fdbserver]下的“public-address”配置项，将其修改为本机IP地址:$ID，

      如Meta节点IP地址为“192.168.65.10”，则修改为192.168.65.10:$ID。

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

2. 修改fdb.cluster文件。

   1. 打开“/etc/foundationdb/fdb.cluster”文件。

      ```shell
      vim /etc/foundationdb/fdb.cluster
      ```

   2. 按“i”进入编辑模式，将文件中的127.0.0.1:4500修改为本机IP地址:4500，例如Meta节点IP地址为192.168.65.10，则修改为192.168.65.10:4500。

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。
   
3. 重启FoundationDB服务。
   
   ```shell
   systemctl restart foundationdb.service
   ```
   
4. 查看FoundationDB服务端口。

```shell
ss -tuln
```

回显如下。

```txt
# Netid      State       Recv-Q      Send-Q            Local Address:Port           Peer Address:Port      Process
# ...
# tcp        LISTEN      0           4096             192.168.65.10:4500                 0.0.0.0:*
# ...
```

### 部署monitor_collector

1. 从编译服务器获取二进制文件以及配置文件，本文编译节点为META节点。

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/monitor_collector_main /opt/3fs/bin/
   rsync -avz meta:/home/3fs/configs/monitor_collector_main.toml /opt/3fs/etc/
   rsync -avz meta:/home/3fs/deploy/systemd/monitor_collector_main.service /usr/lib/systemd/system
   ```

2. 修改配置文件monitor_collector_main.toml。

   1. 打开“/opt/3fs/etc/monitor_collector_main.toml”文件。
      
      ```shell
      vim /opt/3fs/etc/monitor_collector_main.toml 
      ```

   2. 按“i”进入编辑模式，按照如下内容修改配置文件。

      ```txt
      ... 
      [server.base.groups.listener]
      filter_list = ['enp1s0f0np0'] # 查询RDMA网卡名填入
      listen_port = 10000
      listen_queue_depth = 4096
      rdma_listen_ethernet = true
      reuse_port = false
      ...
      # 找到如下配置并进行修改
      [server.monitor_collector.reporter.clickhouse]
      db = '3fs'
      host = '127.0.0.1'
      passwd = 'clickhouse123'
      port = '9123'
      user = 'default' 
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

3. 启动monitor_collector服务。

   ```shell
   systemctl start monitor_collector_main
   ```

4. 检查monitor_collector状态。

   ```shell
   systemctl status monitor_collector_main 
   ```
   
   ![img.png](pictures/installation_guide_3.png)

5. 检查端口情况。

   ```shell
   ss -tuln
   ```
   
   回显如下。

   ```txt
   # Netid      State       Recv-Q      Send-Q            Local Address:Port            Peer Address:Port     Process 
   # ...
   # tcp        LISTEN      0           4096             192.168.65.10:10000                0.0.0.0:*
   # ...
   ```

### 安装管理工具

> **说明：**
> 
> 在所有节点进行操作。

1. 从编译服务器获取二进制文件以及配置文件。

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/admin_cli /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/admin_cli.toml /opt/3fs/etc
   rsync -avz meta:/etc/foundationdb/fdb.cluster /opt/3fs/etc
   rsync -avz meta:/usr/lib64/libfdb_c.so /usr/lib64/
   ```

2. 更新配置文件admin_cli.toml。
   
   1. 打开“/opt/3fs/etc/admin_cli.toml”文件。
      
      ```shell
      vim /opt/3fs/etc/admin_cli.toml
      ```

   2. 按“i”进入编辑模式，按如下信息更新配置文件。

      ```ini
      ... 
      cluster_id = "stage"
      ...
      [fdb]
      clusterFile = '/opt/3fs/etc/fdb.cluster'  
      [mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

3. 查看管理工具是否安装成功。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml help
   ```
   
### 部署Mgmtd Service

1. 从编译服务器获取二进制文件以及配置文件。

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/mgmtd_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{mgmtd_main.toml,mgmtd_main_launcher.toml,mgmtd_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/mgmtd_main.service /usr/lib/systemd/system
   ```
2. 修改配置文件mgmtd_main_app.toml。

   1. 打开“/opt/3fs/etc/mgmtd_main_app.toml”文件。

      ```shell
      vim /opt/3fs/etc/mgmtd_main_app.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      allow_empty_node_id = true 
      node_id = 1 # 修改node_id 为1
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

3. 修改配置文件mgmtd_main_launcher.toml。
   
   1. 打开“/opt/3fs/etc/mgmtd_main_launcher.toml”文件。

      ```shell
      vim /opt/3fs/etc/mgmtd_main_launcher.toml
      ```
      
   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      ...
      cluster_id = "stage"
      ...
      [fdb]
      clusterFile = '/opt/3fs/etc/fdb.cluster'
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

4. 修改配置文件mgmtd_main.toml。

   1. 打开“/opt/3fs/etc/mgmtd_main.toml”文件。

      ```shell
      vim /opt/3fs/etc/mgmtd_main.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      ...
      [server.base.groups.listener]
      filter_list = ['enp1s0f0np0'] # 查询RDMA网卡名填入
      ...
      [server.base.groups.listener]  
      filter_list = ['enp1s0f0np0'] # 查询RDMA网卡名填入
      ...
      [common.monitor.reporters.monitor_collector]
      remote_ip = "192.168.65.10:10000"  # monitor_collector节点ip及端口
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

5. 初始化集群。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "init-cluster --mgmtd /opt/3fs/etc/mgmtd_main.toml 1 1048576 16" 
   ```

   回显如下。
   
   ```txt
   # Init filesystem, root directory layout: chain table ChainTableId(1), chunksize 1048576, stripesize 16 
   # Init config for MGMTD version 1
   ```

6. 启动服务。

   ```shell
   systemctl start mgmtd_main
   ```
   
7. 检查服务状态。

   ```shell
   systemctl status mgmtd_main
   ```
   
   ![img.png](pictures/installation_guide_4.png)

8. 检查端口。

   ```shell
   ss -tuln 
   ```
   
   回显如下。
   
   ```txt
   # Netid      State       Recv-Q      Send-Q            Local Address:Port            Peer Address:Port     Process 
   # ...
   # tcp        LISTEN      0           4096             192.168.65.10:8000                0.0.0.0:*
   # tcp        LISTEN      0           4096             192.168.65.10:9000                0.0.0.0:*
   # ...
   ```

9. 检查集群Nodes List。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-nodes"
   ```

   回显如下。

   ```txt
   # Id     Type     Status               Hostname  Pid      Tags  LastHeartbeatTime    ConfigVersion  ReleaseVersion 
   # 1      MGMTD    PRIMARY_MGMTD        meta      2281735  []    N/A                  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   ```
   
### 部署Meta Service

1. 从编译服务器获取二进制文件以及配置文件。

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/meta_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{meta_main_launcher.toml,meta_main.toml,meta_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/meta_main.service /usr/lib/systemd/system
   ```

2. 更新配置文件meta_main_app.toml。

   1. 打开“/opt/3fs/etc/meta_main_app.toml”文件。

      ```shell
      vim /opt/3fs/etc/meta_main_app.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息更新配置文件。

      ```txt
      allow_empty_node_id = true 
      node_id = 100 # 更新node_id
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

3. 更新配置文件meta_main_launcher.toml。

   1. 打开“/opt/3fs/etc/meta_main_launcher.toml”文件。

      ```shell
      vim /opt/3fs/etc/meta_main_launcher.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息更新配置文件。

      ```txt
      ...
      cluster_id = "stage"
      ...
      [mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

4. 更新配置文件meta_main.toml。

   1. 打开“/opt/3fs/etc/meta_main.toml”文件。

      ```shell
      vim /opt/3fs/etc/meta_main.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息更新配置文件。

      ```txt
      ...
      [server.mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]  
      [common.monitor.reporters.monitor_collector]
      remote_ip = "192.168.65.10:10000"
      ...
      [server.fdb]
      clusterFile = '/opt/3fs/etc/fdb.cluster'
      ...
      [server.base.groups.listener]
      filter_list = ['enp1s0f0np0']
      listen_port = 8001
      ...
      [server.base.groups.listener]
      filter_list = ['enp1s0f0np0']
      listen_port = 9001
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

5. 向Mgmtd Service更新Meta节点配置。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "set-config --type META --file /opt/3fs/etc/meta_main.toml"
   ```

6. 启动服务。

   ```shell
   systemctl start meta_main
   ```

7. 检查服务状态。

   ```shell
   systemctl status meta_main
   ```
   
   ![img.png](pictures/installation_guide_5.png)

8. 检查节点。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-nodes"
   ```
   
   回显如下。

   ```txt
   # Id     Type     Status               Hostname  Pid      Tags  LastHeartbeatTime    ConfigVersion  ReleaseVersion
   # 1      MGMTD    PRIMARY_MGMTD        meta      2281735  []    N/A                  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 100    META     HEARTBEAT_CONNECTED  meta      2281842  []    2025-03-12 17:01:32  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   ```
   
### 部署Storage Service

**SSD盘准备**

1. 查看可以用来挂载的硬盘。

   ```shell
   lsblk
   ```
   
   回显如下。

   ```txt
   # NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
   # ...
   # nvme0n1                   259:0    0  2.9T  0 disk
   # nvme1n1                   259:1    0  2.9T  0 disk
   # nvme2n1                   259:2    0  2.9T  0 disk
   # nvme3n1                   259:3    0  2.9T  0 disk
   # nvme4n1                   259:4    0  2.9T  0 disk
   # nvme5n1                   259:5    0  2.9T  0 disk
   # nvme6n1                   259:6    0  2.9T  0 disk
   # nvme7n1                   259:7    0  2.9T  0 disk
   # ...
   ```

2. 创建目录。

   ```shell
   mkdir -p /storage/data{0..7} 
   mkdir -p /var/log/3fs
   ```

3. 格式化硬盘并进行挂载。

   ```shell
   for i in {0..7};do mkfs.xfs -L data${i} /dev/nvme${i}n1;mount -o noatime,nodiratime -L data${i} /storage/data${i};done 
   mkdir -p /storage/data{0..7}/3fs
   ```
   
   > **说明：**
   > 
   > 本文档环境中的8块NVMe盘是从0~7连续的，可以参考上方的命令，根据实际情况进行调整。 

4. 检查格式化及挂载结果。

   ```shell
   lsblk
   ```
   
   回显如下。

   ```txt
   # NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS 
   # ...
   # nvme0n1                   259:0    0  2.9T  0 disk /storage/data0
   # nvme1n1                   259:1    0  2.9T  0 disk /storage/data1
   # nvme2n1                   259:2    0  2.9T  0 disk /storage/data2
   # nvme3n1                   259:3    0  2.9T  0 disk /storage/data3
   # nvme4n1                   259:4    0  2.9T  0 disk /storage/data4
   # nvme5n1                   259:5    0  2.9T  0 disk /storage/data5
   # nvme6n1                   259:6    0  2.9T  0 disk /storage/data6
   # nvme7n1                   259:7    0  2.9T  0 disk /storage/data7
   # ...
   ```

5. 增加aio请求的最大数。

   ```shell
   sysctl -w fs.aio-max-nr=67108864
   ```

**启动Storage Service**

1. 从编译服务器获取二进制文件以及配置文件。

   ```shell
   mkdir -p /opt/3fs/{bin,etc}
   mkdir -p /var/log/3fs
   rsync -avz meta:/home/3fs/build/bin/storage_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{storage_main_launcher.toml,storage_main.toml,storage_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/storage_main.service /usr/lib/systemd/system
   rsync -avz meta:/usr/lib64/libfdb_c.so /usr/lib64
   ```

2. 更新配置文件storage_main_app.toml。

   1. 打开“/opt/3fs/etc/storage_main_app.toml”文件。

      ```shell
      vim /opt/3fs/etc/storage_main_app.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      allow_empty_node_id = true 
      node_id = 10001   	# 更新node_id 注意几个storage节点的node_id不同
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

3. 更新配置文件storage_main_launcher.toml。

   1. 打开“/opt/3fs/etc/storage_main_launcher.toml”文件。

      ```shell
      vim /opt/3fs/etc/storage_main_launcher.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      ... 
      cluster_id = "stage"
      ...
      [mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

4. 更新配置文件storage_main.toml。

   1. 打开“/opt/3fs/etc/storage_main.toml”文件。

      ```shell
      vim /opt/3fs/etc/storage_main.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      ... 
      [server.base.groups.listener]
      filter_list = ['enp133s0f0np0'] # 查询RDMA网卡名填入
      listen_port = 8000
      ...
      [server.base.groups.listener]
      filter_list = ['enp133s0f0np0'] # 查询RDMA网卡名填入
      listen_port = 9000
      ...
      [server.mgmtd]
      mgmtd_server_address = ["RDMA://192.168.65.10:8000"]
      ...
      [common.monitor.reporters.monitor_collector]
      remote_ip = "192.168.65.10:10000"
      ...
      [server.targets]
      target_paths = ["/storage/data0/3fs","/storage/data1/3fs","/storage/data2/3fs","/storage/data3/3fs","/storage/data4/3fs","/storage/data5/3fs","/storage/data6/3fs","/storage/data7/3fs"]
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

5. 向Mgmtd Service依次更新Storage节点配置。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "set-config --type STORAGE --file /opt/3fs/etc/storage_main.toml"
   ```

6. 启动服务。

   ```shell
   systemctl start storage_main
   ```

7. 检查服务状态。

   ```shell
   systemctl status storage_main
   ```
   
   ![img.png](pictures/installation_guide_6.png)

8. 检查集群Nodes List。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-nodes" 
   ```

   回显如下。

   ```txt
   # Id     Type     Status               Hostname  Pid      Tags  LastHeartbeatTime    ConfigVersion  ReleaseVersion 
   # 1      MGMTD    PRIMARY_MGMTD        meta      2281735  []    N/A                  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 100    META     HEARTBEAT_CONNECTED  meta      2281842  []    2025-03-12 17:01:32  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 10001  STORAGE  HEARTBEAT_CONNECTED  storage1  3294593  []    2025-03-12 17:38:13  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 10002  STORAGE  HEARTBEAT_CONNECTED  storage2  476286   []    2025-03-12 17:38:12  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 10003  STORAGE  HEARTBEAT_CONNECTED  storage3  2173767  []    2025-03-12 17:38:12  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   ```

### 创建admin user、storage targets和chain table

1. 创建admin user。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "user-add --root --admin 0 root" 
   ```
   
   回显如下。

   ```txt
   # Uid                0 
   # Name               root
   # Token              AAB7sN/h8QBs7/+B2wBQ03Lp(Expired at N/A)
   # IsRootUser         true
   # IsAdmin            true
   # Gid                0
   ```

2. 安装Python依赖。

   ```shell
   pip3 install -r /home/3fs/deploy/data_placement/requirements.txt
   ```

3. 创建chain Table。

   ```shell
   cd /home 
   python3 /home/3fs/deploy/data_placement/src/model/data_placement.py -ql -relax -type CR --num_nodes 3 --replication_factor 3 --min_targets_per_disk 6
   ```
   
   其中：
   - --num_nodes：存储节点数量。
   - --replication_factor：副本因子。
   
   执行成功会在当前目录下生成一个“output/DataPlacementModel-v_*”文件夹，如“/home/output/DataPlacementModel-v_3-b_6-r_6-k_3-λ_3-lb_3-ub_3”。

4. 计算chain。

   ```shell
   python3 /home/3fs/deploy/data_placement/src/setup/gen_chain_table.py \
     --chain_table_type CR --node_id_begin 10001 --node_id_end 10003 \
     --num_disks_per_node 8 --num_targets_per_disk 6 \
     --target_id_prefix 1 --chain_id_prefix 9 \
     --incidence_matrix_path /home/output/DataPlacementModel-v_3-b_6-r_6-k_3-λ_3-lb_3-ub_3/incidence_matrix.pickle
   ```
   
   其中：
   - --node_id_begin：storage节点NodeId开始值。
   - --node_id_end：storage节点NodeId结束值。
   - --num_disks_per_node：每个存储节点挂载了几块硬盘。
   - -num_targets_per_disk：每个挂载的硬盘有几个target。
   - --incidence_matrix_path：3生成的文件路径。

   执行成功后，查看“output”目录下是否产生了以下文件。

   ```txt
   -rw-r--r--  1 root root  2387 Mar  6 11:55 generated_chains.csv 
   -rw-r--r--  1 root root   488 Mar  6 11:55 generated_chain_table.csv
   -rw-r--r--  1 root root 15984 Mar  6 11:55 remove_target_cmd.txt
   ```

5. 创建storage target。

   ```shell
   /opt/3fs/bin/admin_cli --cfg /opt/3fs/etc/admin_cli.toml --config.user_info.token $(<"/opt/3fs/etc/token.txt") < /home/output/create_target_cmd.txt
   ```

6. 上传chains到mgmtd service。

   ```shell
   /opt/3fs/bin/admin_cli --cfg /opt/3fs/etc/admin_cli.toml --config.user_info.token $(<"/opt/3fs/etc/token.txt") "upload-chains /home/output/generated_chains.csv"
   ```

7. 上传chain table到mgmtd service。

   ```shell
   /opt/3fs/bin/admin_cli --cfg /opt/3fs/etc/admin_cli.toml --config.user_info.token $(<"/opt/3fs/etc/token.txt") "upload-chain-table --desc stage 1 /home/output/generated_chain_table.csv"
   ```

8. 查看list-chains。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-chains" 
   ```
   
   回显如下。

   ```shell
   # ChainId    ReferencedBy  ChainVersion  Status   PreferredOrder  Target                          Target   Target 
   # 900100001  1             1             SERVING  []              101000300101(SERVING-UPTODATE)  101000200101(SERVING-UPTODATE)  101000100101(SERVING-UPTODATE)
   # 900100002  1             1             SERVING  []              101000300102(SERVING-UPTODATE)  101000200102(SERVING-UPTODATE)  101000100102(SERVING-UPTODATE)
   # ...
   ```

### 部署FUSE客户端

1. 从编译服务器获取二进制文件以及配置文件。

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   mkdir -p /home/fio
   rsync -avz meta:/home/3fs/build/bin/hf3fs_fuse_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/build/bin/admin_cli /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{hf3fs_fuse_main_launcher.toml,hf3fs_fuse_main.toml,hf3fs_fuse_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/hf3fs_fuse_main.service /usr/lib/systemd/system
   rsync -avz meta:/home/3fs/build/src/lib/api/libhf3fs_api_shared.so /usr/lib
   rsync -avz meta:/opt/3fs/etc/token.txt /opt/3fs/etc
   rsync -avz meta:/usr/lib64/libfdb_c.so /usr/lib64
   rsync -avz meta:/home/3fs/benchmarks/fio_usrbio/hf3fs_usrbio.so /usr/lib64
   rsync -avz meta:/home/fio/fio /home/fio
   ```

2. 创建挂载点。

   ```shell
   mkdir -p /3fs/stage
   ```

3. 更新配置文件hf3fs_fuse_main_launcher.toml。

   1. 打开“/opt/3fs/etc/hf3fs_fuse_main_launcher.toml”文件。

      ```shell
      vim /opt/3fs/etc/hf3fs_fuse_main_launcher.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      ... 
      cluster_id = "stage"
      mountpoint = '/3fs/stage'
      token_file = '/opt/3fs/etc/token.txt'
      ...
      [mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

4. 更新配置文件hf3fs_fuse_main.toml。

   1. 打开“/opt/3fs/etc/hf3fs_fuse_main.toml”文件。

      ```shell
      vim /opt/3fs/etc/hf3fs_fuse_main.toml
      ```

   2. 按“i”进入编辑模式，按照如下信息修改配置文件。

      ```txt
      ... 
      [mgmtd]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      [common.monitor.reporters.monitor_collector]
      remote_ip = "192.168.65.10:10000"
      ...
      ```

   3. 按“Esc”键退出编辑模式，输入:wq!，按“Enter”键保存退出文件。

5. 向Mgmtd节点更新配置文件。

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "set-config --type FUSE --file /opt/3fs/etc/hf3fs_fuse_main.toml"
   ```

6. 启动服务。

   ```shell
   systemctl start hf3fs_fuse_main
   ```

7. 检查服务状态。

   ```shell
   systemctl status hf3fs_fuse_main
   ```
   
   ![img.png](pictures/installation_guide_7.png)

8. 检查挂载点。

   ```shell
   df -h 
   ```

   回显如下。

   ```txt
   # Filesystem                         Size  Used Avail Use% Mounted on 
   # ...
   # hf3fs.stage                         70T  650G   70T   1% /3fs/stage
   ```

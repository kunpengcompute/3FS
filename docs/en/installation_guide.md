# Installation Guide

## Environment Requirements

**Client Hardware**

| Project   | Specifications                       |
|-------|---------------------------|
| CPU model| Kunpeng 920 processor            |
| Cores  | 2 x 64                   |
| Frequency   | 2,600 MHz                  |
| Memory size | 16 × 16 GB               |
| Memory frequency | 2,933 MHz                  |
| NIC   | Mellanox 100GE ConnectX-6 |

**Server Hardware**

| Project      | Specifications                          |
|----------|------------------------------|
| CPU model   | Kunpeng 920 processor               |
| Cores     | 2 x 64                      |
| Frequency      | 2,600 MHz                     |
| Memory size    | 32 × 16 GB                  |
| Memory frequency    | 2,933 MHz                     |
| NIC      | Mellanox 100GE ConnectX-6    |
| NVMe SSD | 8 × ES3000 V5 3.2TB NVMe SSD|

**Software**

| Project                 | Version                     | How to Obtain                                                                                                                                    |
|---------------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| OS               | openEuler 22.03 LTS SP4 | [Link](https://mirrors.huaweicloud.com/openeuler/openEuler-22.03-LTS-SP4/ISO/aarch64/openEuler-22.03-LTS-SP4-everything-aarch64-dvd.iso)|
| rust                | 1.85.0                  | [Link](https://static.rust-lang.org/dist/rust-1.85.0-aarch64-unknown-linux-gnu.tar.xz)                                                  |
| FoundationDB Client | 7.3.63                  | [Link](https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-clients-7.3.63-1.el9.aarch64.rpm)                    |
| FoundationDB Server | 7.3.63                  | [Link](https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-server-7.3.63-1.el9.aarch64.rpm)                     |
| BiSheng compiler              | 4.2.0                   | [Link](https://mirrors.huaweicloud.com/kunpeng/archive/compiler/bisheng_compiler/BiShengCompiler-4.2.0-aarch64-linux.tar.gz)            |
| Libfuse             | 3.16.1                  | [Link](https://github.com/libfuse/libfuse/releases/download/fuse-3.16.1/fuse-3.16.1.tar.gz)                                             |

**Node Information**

| Node         | IP Address         | Memory   | SSD     | RDMA NIC          | OS                   |
|-------------|---------------|-------|-----------|------------------|-------------------------|
| meta        | 192.168.65.10 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| fuseclient1 | 192.168.65.11 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| fuseclient2 | 192.168.65.12 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| fuseclient3 | 192.168.65.13 | 256GB | -         | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| storage1    | 192.168.65.14 | 512GB | 3.2TB * 8 | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| storage2    | 192.168.65.15 | 512GB | 3.2TB * 8 | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |
| storage3    | 192.168.65.16 | 512GB | 3.2TB * 8 | 100GE ConnectX-6 | openEuler 22.03 LTS SP4 |

## Preparing the Environment

### Disabling the Firewall and Configuring SELinux

> **Note:**
>
> - Perform this operation on all nodes.
> - Disable the firewall only in a trusted intranet or offline test environment. In the production environment, the firewall must be enabled and required ports must be precisely allowed.
> - Disabling SELinux will invalidate the MAC mechanism of the system. You are advised to disable SELinux only in the test environment.
> - In the production environment, the enforcing mode must be retained, and the audit2allow tool must be used to generate custom policies that adapt to services.

1. Disable the firewall.

   ```shell
   systemctl stop firewalld 
   systemctl disable firewalld
   systemctl status firewalld
   ```
    
    ![img.png](pictures/installation_guide_1.png)

2. Set SELinux to the permissive mode.

   1. Open the **/etc/selinux/config** file.
      
      ```shell
      vi /etc/selinux/config  
      ```
      
   2. Press **i** to enter the insert mode and modify the following content in the file:

      ```ini
      SELINUX=permissive
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

      ![img.png](pictures/installation_guide_2.png)

   4. Restart the server to apply the modification.

### Configuring Host Names and the hosts File

> **Note:**
> 
> Perform this operation on all nodes.

1. Set the name of each node according to the cluster environment plan. For example, set the name of the Meta node as follows:

   ```shell
   hostnamectl --static set-hostname meta
   ```
   
2. Enter the IP address of the Meta node in the **/etc/hosts** file of each node.
   
      1. Open the **/etc/hosts** file.
    
         ```shell
         vi /etc/hosts
         ```     

      2. Press **i** to enter the insert mode and add the following information to the file:

         ```txt
         192.168.65.10 meta
         ```     

      3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

### Synchronizing the Cluster Time

> **Note:**
>
> Perform this operation on all nodes.

1. Install the NTP and ntpdate tools.

   ```shell
   yum install -y ntp ntpdate
   ```

2. Back up the original configuration on each node.

   ```shell
   cd /etc && mv ntp.conf ntp.conf.bak
   ```

3. Edit the NTP configuration file on the Meta node.

   1. Open the NTP configuration file.

      ```shell
      vi /etc/ntp.conf
      ```

   2. Press **i** to enter the insert mode and edit the configuration file according to the following content:

      ```txt
      restrict 127.0.0.1 
      restrict ::1
      restrict 192.168.65.10 mask 255.255.255.0
      server 127.127.1.0
      fudge 127.127.1.0 stratum 8
      # Hosts on local network are less restricted.
      restrict 192.168.65.10 mask 255.255.255.0 nomodify notrap  
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.
   
4. Enable the NTPD service on the Meta node.

   ```shell
   systemctl start ntpd 
   systemctl enable ntpd
   systemctl status ntpd
   ```
   
   ![img.png](pictures/installation_guide_3.png)

5. Edit the NTP configuration file on nodes other than Meta.

   1. Open the NTP configuration file.

      ```shell
      vi /etc/ntp.conf
      ```

   2. Press **i** to enter the insert mode and add the IP address of the Meta node to the configuration file.

      ```txt
      server 192.168.65.10 
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.
   4. Forcibly synchronize the server time on all nodes except the Meta node.

      ```shell
      ntpdate meta 
      ```

   5. Write the hardware clock to all nodes except the Meta node to prevent the clock from becoming invalid after a restart.

      ```shell
      hwclock -w
      ```

   6. Install and start the crontab tool.

      ```shell
      yum install -y crontabs 
      chkconfig crond on
      systemctl start crond
      crontab -e
      ```

   7. Synchronize time with the Meta node every 10 minutes.

      ```shell
      */10 * * * * /usr/sbin/ntpdate 192.168.65.10
      ```
      
## Setting Up the Compilation Environment

### Installing Compilation Dependencies

```shell
yum install cmake libuv-devel lz4-devel xz-devel double-conversion-devel \
            libdwarf libdwarf-devel libunwind libunwind-devel libaio-devel \
            gflags-devel glog glog-devel gtest-devel gmock-devel gperftools-devel \
            gperftools openssl-devel gcc gcc-c++ boost* libatomic autoconf libevent-devel \
            libibverbs libibverbs-devel cargo numactl-devel lld gperftools-devel gperftools \
            double-conversion libibverbs rsync gperftools-libs glibc-devel python3-devel \
            meson vim jemalloc -y 
```

### Installing Rust

```shell
cd /home
wget https://static.rust-lang.org/dist/rust-1.85.0-aarch64-unknown-linux-gnu.tar.xz 
tar -xvf rust-1.85.0-aarch64-unknown-linux-gnu.tar.xz 
cd rust-1.85.0-aarch64-unknown-linux-gnu 
sh install.sh
```

### Installing FoundationDB

```shell
wget https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-clients-7.3.63-1.el9.aarch64.rpm 
wget https://github.com/apple/foundationdb/releases/download/7.3.63/foundationdb-server-7.3.63-1.el9.aarch64.rpm 
rpm -ivh foundationdb-clients-7.3.63-1.el9.aarch64.rpm 
rpm -ivh foundationdb-server-7.3.63-1.el9.aarch64.rpm
```

### Installing the BiSheng Compiler

1. Obtain the installation package and decompress it.

   ```shell
   cd /home 
   wget https://mirrors.huaweicloud.com/kunpeng/archive/compiler/bisheng_compiler/BiShengCompiler-4.2.0-aarch64-linux.tar.gz
   tar -xvf BiShengCompiler-4.2.0-aarch64-linux.tar.gz
   ```

2. Set a temporary environment variable.

   ```shell
   export PATH=/home/BiShengCompiler-4.2.0-aarch64-linux/bin:$PATH
   ```

3. Check the compiler version.

   ```shell
   clang -v 
   ```
   
   The command output is as follows.

   ```txt
   BiSheng Enterprise 4.2.0.B009 clang version 17.0.6 (958fd14d28f0) 
   Target: aarch64-unknown-linux-gnu
   Thread model: posix InstalledDir: /home/BiShengCompiler-4.2.0-aarch64-linux/bin
   Found candidate GCC installation: /usr/lib/gcc/aarch64-linux-gnu/10.3.1
   Selected GCC installation: /usr/lib/gcc/aarch64-linux-gnu/10.3.1
   Candidate multilib: .;@m64
   Selected multilib: .;@m64
   ```
   
### Installing Libfuse

1. Download Libfuse.

   ```shell
   cd /home 
   wget https://github.com/libfuse/libfuse/releases/download/fuse-3.16.1/fuse-3.16.1.tar.gz
   ```

2. Decompress and install the Libfuse package.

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
   
## Obtaining and Compiling Source Code

1. Set the library path.

   ```shell
   export LD_LIBRARY_PATH=/usr/local/lib64:/usr/local/lib:/usr/local:/usr/lib:/usr/lib64:$LD_LIBRARY_PATH
   ```

2. Download and compile 3FS.

   ```shell
   cd /home 
   git clone https://github.com/deepseek-ai/3fs
   cd 3fs
   git checkout 497941599c2ed7cefe2878b5c35dbd18f25a0415
   git submodule update --init --recursive
   ./patches/apply.sh
   ```

3. Download the patch to the root directory of 3FS by following the software requirements and integrate the adaptation patch into 3FS.

   ```shell
   cd /home
   wget https://gitcode.com/boostkit/3FS/blob/master/openeuler_3fs.patch
   wget https://gitcode.com/boostkit/3FS/blob/master/openeuler_3fs_folly.patch
   cd 3fs
   patch -p1 < /home/openeuler_3fs.patch
   cd third_party/folly
   patch -p1 < /home/openeuler_3fs_folly.patch
   ```

   The patching is successful if the following information is displayed.

   ![img.png](pictures/installation_guide_8.png)

4. Compile 3FS.

   ```shell
   cd /home/3fs
   cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
   cmake --build build -j
   ```

5. Check the compilation result.

   ```shell
   cd build/bin 
   ls
   ```
   
   ![img.png](pictures/installation_guide_9.png)

6. Compile the USRBIO tool for fio tests on the native client.

   1. Obtain the fio code and compile it.

      ```shell
      cd /home
      git clone https://github.com/axboe/fio.git
      cd fio
      ./configure
      make
      make install
      ```

   2. Go to the **3fs/benchmarks/fio_usrbio** directory and perform compilation.

   ```shell
   cd /home/3fs/benchmarks/fio_usrbio
   make HF3FS_LIB_DIR=${HF3FS_LIB_DIR} HF3FS_INCLUDE_DIR=${HF3FS_INCLUDE_DIR} FIO_SRC_DIR=${FIO_SRC_DIR}
   ```

   The involved path parameters are as follows:
   - Replace the path in **${ }** in the command with the actual path, for example, **HF3FS_LIB_DIR=/home/3fs/build/src/lib/api HF3FS_INCLUDE_DIR=/home/3fs/src/lib/api FIO_SRC_DIR=/home/fio**.
   - The default path of **HF3FS_LIB_DIR** is **/home/3fs/build/src/lib/api**.
   - The default path of **HF3FS_INCLUDE_DIR** is **/home/3fs/src/lib/api**.
   - The default path of **FIO_SRC_DIR** is the **fio** home directory (containing the **config-host.h** file), for example, **/home/fio**.

After the compilation is complete, the **hf3fs_usrbio.so** file is generated in the **/home/3fs/benchmarks/fio_usrbio** directory.

## Deploying 3FS

### Installing ClickHouse

1. Obtain the installation package and install it.

   ```shell
   cd /home
   curl -k https://clickhouse.com/ | sh
   sudo ./clickhouse install
   ```

2. When "Allow server to accept connections from the network (default is localhost only), [y/N]" is displayed, enter **y** and press **Enter**.

3. After the installation is complete, enter the password as prompted and press **Enter**. In this document, **clickhouse123** is used as an example password.

4. Change the default port of ClickHouse.

   ```shell
   chmod 660 /etc/clickhouse-server/config.xml
   vim /etc/clickhouse-server/config.xml
   ```

5. Locate the **<tcp_port>** tag and change the port number to **9123**.
   
   ```txt
   ... 
   <tcp_port>9123</tcp_port>
   ...
   ```

6. Start ClickHouse.
   
   ```shell
   clickhouse start
   ```

7. Create a metric table.

   ```shell
   clickhouse-client --port 9123 --password 'clickhouse123' -n  < /home/3fs/deploy/sql/3fs-monitor.sql
   ```

### Updating FoundationDB Configurations

1. Modify the **foundationdb.conf** file.

   1. Open the **/etc/foundationdb/foundationdb.conf** file.

      ```shell
      vim /etc/foundationdb/foundationdb.conf
      ```

   2. Press **i** to enter the insert mode, locate the **public-address** configuration item under **[fdbserver]**, and change its value to *Local IP address: $ID*.

      For example, if the IP address of the Meta node is **192.168.65.10**, change the value to **192.168.65.10:$ID**.

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

2. Modify the **fdb.cluster** file.

   1. Open the **/etc/foundationdb/fdb.cluster** file.

      ```shell
      vim /etc/foundationdb/fdb.cluster
      ```

   2. Press **i** to enter the insert mode and change **127.0.0.1:4500** in the file to local_IP_address<strong>:4500</strong>. For example, if the IP address of the Meta node is **192.168.65.10**, change it to **192.168.65.10:4500**.

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.
   
3. Restart the FoundationDB service.
   
   ```shell
   systemctl restart foundationdb.service
   ```
   
4. Check the FoundationDB service port.

```shell
ss -tuln
```

The command output is as follows:

```txt
# Netid      State       Recv-Q      Send-Q            Local Address:Port           Peer Address:Port      Process
# ...
# tcp        LISTEN      0           4096             192.168.65.10:4500                 0.0.0.0:*
# ...
```

### Deploying monitor_collector

1. Obtain the binary file and configuration file from the compilation server. In this document, the compilation node is the META node.

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/monitor_collector_main /opt/3fs/bin/
   rsync -avz meta:/home/3fs/configs/monitor_collector_main.toml /opt/3fs/etc/
   rsync -avz meta:/home/3fs/deploy/systemd/monitor_collector_main.service /usr/lib/systemd/system
   ```

2. Modify the **monitor_collector_main.toml** configuration file.

   1. Open the **/opt/3fs/etc/monitor_collector_main.toml** file.
      
      ```shell
      vim /opt/3fs/etc/monitor_collector_main.toml 
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      ... 
      [server.base.groups.listener]
      filter_list = ['enp1s0f0np0'] # Enter the RDMA NIC name.
      listen_port = 10000
      listen_queue_depth = 4096
      rdma_listen_ethernet = true
      reuse_port = false
      ...
      # Find the following configuration and modify it:
      [server.monitor_collector.reporter.clickhouse]
      db = '3fs'
      host = '127.0.0.1'
      passwd = 'clickhouse123'
      port = '9123'
      user = 'default' 
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

3. Start the monitor_collector service.

   ```shell
   systemctl start monitor_collector_main
   ```

4. Check the status of monitor_collector.

   ```shell
   systemctl status monitor_collector_main 
   ```
   
   ![img.png](pictures/installation_guide_3.png)

5. Check the port status.

   ```shell
   ss -tuln
   ```
   
   The command output is as follows:

   ```txt
   # Netid      State       Recv-Q      Send-Q            Local Address:Port            Peer Address:Port     Process 
   # ...
   # tcp        LISTEN      0           4096             192.168.65.10:10000                0.0.0.0:*
   # ...
   ```

### Installing the Management Tool

> **Note:**
> 
> Perform this operation on all nodes.

1. Obtain the binary file and configuration file from the compilation server.

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/admin_cli /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/admin_cli.toml /opt/3fs/etc
   rsync -avz meta:/etc/foundationdb/fdb.cluster /opt/3fs/etc
   rsync -avz meta:/usr/lib64/libfdb_c.so /usr/lib64/
   ```

2. Update the **admin_cli.toml** configuration file.
   
   1. Open the **/opt/3fs/etc/admin_cli.toml** file.
      
      ```shell
      vim /opt/3fs/etc/admin_cli.toml
      ```

   2. Press **i** to enter the insert mode and update the configuration file as follows:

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

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

3. Check whether the management tool is successfully installed.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml help
   ```
   
### Deploying the Mgmtd Service

1. Obtain the binary file and configuration file from the compilation server.

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/mgmtd_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{mgmtd_main.toml,mgmtd_main_launcher.toml,mgmtd_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/mgmtd_main.service /usr/lib/systemd/system
   ```
   
2. Modify the **mgmtd_main_app.toml** configuration file.

   1. Open the **/opt/3fs/etc/mgmtd_main_app.toml** file.

      ```shell
      vim /opt/3fs/etc/mgmtd_main_app.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      allow_empty_node_id = true 
      node_id = 1 # Change the node ID to 1.
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

3. Modify the **mgmtd_main_launcher.toml** configuration file.
   
   1. Open the **/opt/3fs/etc/mgmtd_main_launcher.toml** file.

      ```shell
      vim /opt/3fs/etc/mgmtd_main_launcher.toml
      ```
      
   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      ...
      cluster_id = "stage"
      ...
      [fdb]
      clusterFile = '/opt/3fs/etc/fdb.cluster'
      ...
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

4. Modify the **mgmtd_main.toml** configuration file.

   1. Open the **/opt/3fs/etc/mgmtd_main.toml** file.

      ```shell
      vim /opt/3fs/etc/mgmtd_main.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      ...
      [server.base.groups.listener]
      filter_list = ['enp1s0f0np0'] # Enter the RDMA NIC name.
      ...
      [server.base.groups.listener]  
      filter_list = ['enp1s0f0np0'] # Enter the RDMA NIC name.
      ...
      [common.monitor.reporters.monitor_collector]
      remote_ip = "192.168.65.10:10000"  # IP address and port of the monitor_collector node
      ...
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

5. Initialize the cluster.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "init-cluster --mgmtd /opt/3fs/etc/mgmtd_main.toml 1 1048576 16" 
   ```

   The command output is as follows:
   
   ```txt
   # Init filesystem, root directory layout: chain table ChainTableId(1), chunksize 1048576, stripesize 16 
   # Init config for MGMTD version 1
   ```

6. Start the service.

   ```shell
   systemctl start mgmtd_main
   ```
   
7. Check the service status.

   ```shell
   systemctl status mgmtd_main
   ```
   
   ![img.png](pictures/installation_guide_4.png)

8. Check the port.

   ```shell
   ss -tuln 
   ```
   
   The command output is as follows:
   
   ```txt
   # Netid      State       Recv-Q      Send-Q            Local Address:Port            Peer Address:Port     Process 
   # ...
   # tcp        LISTEN      0           4096             192.168.65.10:8000                0.0.0.0:*
   # tcp        LISTEN      0           4096             192.168.65.10:9000                0.0.0.0:*
   # ...
   ```

9. Check the cluster node list.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-nodes"
   ```

   The command output is as follows:

   ```txt
   # Id     Type     Status               Hostname  Pid      Tags  LastHeartbeatTime    ConfigVersion  ReleaseVersion 
   # 1      MGMTD    PRIMARY_MGMTD        meta      2281735  []    N/A                  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   ```
   
### Deploying the Meta Service

1. Obtain the binary file and configuration file from the compilation server.

   ```shell
   mkdir -p /var/log/3fs 
   mkdir -p /opt/3fs/{bin,etc}
   rsync -avz meta:/home/3fs/build/bin/meta_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{meta_main_launcher.toml,meta_main.toml,meta_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/meta_main.service /usr/lib/systemd/system
   ```

2. Update the **meta_main_app.toml** configuration file.

   1. Open the **/opt/3fs/etc/meta_main_app.toml** file.

      ```shell
      vim /opt/3fs/etc/meta_main_app.toml
      ```

   2. Press **i** to enter the insert mode and update the configuration file as follows:

      ```txt
      allow_empty_node_id = true 
      node_id = 100 # Update the node ID.
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

3. Update the **meta_main_launcher.toml** configuration file.

   1. Open the **/opt/3fs/etc/meta_main_launcher.toml** file.

      ```shell
      vim /opt/3fs/etc/meta_main_launcher.toml
      ```

   2. Press **i** to enter the insert mode and update the configuration file as follows:

      ```txt
      ...
      cluster_id = "stage"
      ...
      [mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

4. Update the **meta_main.toml** configuration file.

   1. Open the **/opt/3fs/etc/meta_main.toml** file.

      ```shell
      vim /opt/3fs/etc/meta_main.toml
      ```

   2. Press **i** to enter the insert mode and update the configuration file as follows:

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

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

5. Update the Meta node configuration to the Mgmtd service.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "set-config --type META --file /opt/3fs/etc/meta_main.toml"
   ```

6. Start the service.

   ```shell
   systemctl start meta_main
   ```

7. Check the service status.

   ```shell
   systemctl status meta_main
   ```
   
   ![img.png](pictures/installation_guide_5.png)

8. Check nodes.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-nodes"
   ```
   
   The command output is as follows:

   ```txt
   # Id     Type     Status               Hostname  Pid      Tags  LastHeartbeatTime    ConfigVersion  ReleaseVersion
   # 1      MGMTD    PRIMARY_MGMTD        meta      2281735  []    N/A                  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 100    META     HEARTBEAT_CONNECTED  meta      2281842  []    2025-03-12 17:01:32  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   ```
   
### Deploying the Storage Service

**Preparing SSDs**

1. Check the disks that can be mounted.

   ```shell
   lsblk
   ```
   
   The command output is as follows:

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

2. Create a directory.

   ```shell
   mkdir -p /storage/data{0..7} 
   mkdir -p /var/log/3fs
   ```

3. Format and mount disks.

   ```shell
   for i in {0..7};do mkfs.xfs -L data${i} /dev/nvme${i}n1;mount -o noatime,nodiratime -L data${i} /storage/data${i};done 
   mkdir -p /storage/data{0..7}/3fs
   ```
   
   > **Note:**
   > 
   > The eight NVMe drives in this document are indexed from 0 to 7, which can be adjusted.

4. Check the formatting and mounting results.

   ```shell
   lsblk
   ```
   
   The command output is as follows:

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

5. Increase the maximum number of AIO requests.

   ```shell
   sysctl -w fs.aio-max-nr=67108864
   ```

**Starting the Storage Service**

1. Obtain the binary file and configuration file from the compilation server.

   ```shell
   mkdir -p /opt/3fs/{bin,etc}
   mkdir -p /var/log/3fs
   rsync -avz meta:/home/3fs/build/bin/storage_main /opt/3fs/bin
   rsync -avz meta:/home/3fs/configs/{storage_main_launcher.toml,storage_main.toml,storage_main_app.toml} /opt/3fs/etc
   rsync -avz meta:/home/3fs/deploy/systemd/storage_main.service /usr/lib/systemd/system
   rsync -avz meta:/usr/lib64/libfdb_c.so /usr/lib64
   ```

2. Update the **storage_main_app.toml** configuration file.

   1. Open the **/opt/3fs/etc/storage_main_app.toml** file.

      ```shell
      vim /opt/3fs/etc/storage_main_app.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      allow_empty_node_id = true 
      node_id = 10001   	# Update the node ID. The node ID of each storage node must be unique.
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

3. Update the **storage_main_launcher.toml** configuration file.

   1. Open the **/opt/3fs/etc/storage_main_launcher.toml** file.

      ```shell
      vim /opt/3fs/etc/storage_main_launcher.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      ... 
      cluster_id = "stage"
      ...
      [mgmtd_client]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

4. Update the **storage_main.toml** configuration file.

   1. Open the **/opt/3fs/etc/storage_main.toml** file.

      ```shell
      vim /opt/3fs/etc/storage_main.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      ... 
      [server.base.groups.listener]
      filter_list = ['enp133s0f0np0'] # Enter the RDMA NIC name.
      listen_port = 8000
      ...
      [server.base.groups.listener]
      filter_list = ['enp133s0f0np0'] # Enter the RDMA NIC name.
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

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

5. Update the configuration of each storage node to the Mgmtd Service.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "set-config --type STORAGE --file /opt/3fs/etc/storage_main.toml"
   ```

6. Start the service.

   ```shell
   systemctl start storage_main
   ```

7. Check the service status.

   ```shell
   systemctl status storage_main
   ```
   
   ![img.png](pictures/installation_guide_6.png)

8. Check the cluster node list.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-nodes" 
   ```

   The command output is as follows:

   ```txt
   # Id     Type     Status               Hostname  Pid      Tags  LastHeartbeatTime    ConfigVersion  ReleaseVersion 
   # 1      MGMTD    PRIMARY_MGMTD        meta      2281735  []    N/A                  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 100    META     HEARTBEAT_CONNECTED  meta      2281842  []    2025-03-12 17:01:32  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 10001  STORAGE  HEARTBEAT_CONNECTED  storage1  3294593  []    2025-03-12 17:38:13  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 10002  STORAGE  HEARTBEAT_CONNECTED  storage2  476286   []    2025-03-12 17:38:12  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   # 10003  STORAGE  HEARTBEAT_CONNECTED  storage3  2173767  []    2025-03-12 17:38:12  1(UPTODATE)   250228-dev-1-999999-923bdd7c
   ```

### Creating the Admin User, Storage Targets, and Chain Table

1. Create an admin user.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "user-add --root --admin 0 root" 
   ```
   
   The command output is as follows:

   ```txt
   # Uid                0 
   # Name               root
   # Token              AAB7sN/h8QBs7/+B2wBQ03Lp(Expired at N/A)
   # IsRootUser         true
   # IsAdmin            true
   # Gid                0
   ```

2. Install the Python dependencies.

   ```shell
   pip3 install -r /home/3fs/deploy/data_placement/requirements.txt
   ```

3. Create a chain table.

   ```shell
   cd /home 
   python3 /home/3fs/deploy/data_placement/src/model/data_placement.py -ql -relax -type CR --num_nodes 3 --replication_factor 3 --min_targets_per_disk 6
   ```
   
   In the preceding information:
   - --**num_nodes**: number of storage nodes
   - --**replication_factor**: replication factor
   
   If the command is executed successfully, an **output/DataPlacementModel-v_*** folder is generated in the current directory, for example, **/home/output/DataPlacementModel-v_3-b_6-r_6-k_3-λ_3-lb_3-ub_3**.

4. Calculate chains.

   ```shell
   python3 /home/3fs/deploy/data_placement/src/setup/gen_chain_table.py \
     --chain_table_type CR --node_id_begin 10001 --node_id_end 10003 \
     --num_disks_per_node 8 --num_targets_per_disk 6 \
     --target_id_prefix 1 --chain_id_prefix 9 \
     --incidence_matrix_path /home/output/DataPlacementModel-v_3-b_6-r_6-k_3-λ_3-lb_3-ub_3/incidence_matrix.pickle
   ```
   
   In the preceding information:
   - --**node_id_begin**: start ID of a storage node
   - --**node_id_end**: end ID of a storage node
   - --**num_disks_per_node**: number of disks mounted to each storage node
   - -**num_targets_per_disk**: number of targets on each mounted disk
   - --**incidence_matrix_path**: path of the file generated in step 3

   After the execution is successful, check whether the following files are generated in the **output** directory.

   ```txt
   -rw-r--r--  1 root root  2387 Mar  6 11:55 generated_chains.csv 
   -rw-r--r--  1 root root   488 Mar  6 11:55 generated_chain_table.csv
   -rw-r--r--  1 root root 15984 Mar  6 11:55 remove_target_cmd.txt
   ```

5. Create a storage target.

   ```shell
   /opt/3fs/bin/admin_cli --cfg /opt/3fs/etc/admin_cli.toml --config.user_info.token $(<"/opt/3fs/etc/token.txt") < /home/output/create_target_cmd.txt
   ```

6. Upload the chains to the Mgmtd Service.

   ```shell
   /opt/3fs/bin/admin_cli --cfg /opt/3fs/etc/admin_cli.toml --config.user_info.token $(<"/opt/3fs/etc/token.txt") "upload-chains /home/output/generated_chains.csv"
   ```

7. Upload the chain table to the Mgmtd Service.

   ```shell
   /opt/3fs/bin/admin_cli --cfg /opt/3fs/etc/admin_cli.toml --config.user_info.token $(<"/opt/3fs/etc/token.txt") "upload-chain-table --desc stage 1 /home/output/generated_chain_table.csv"
   ```

8. List chains.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "list-chains" 
   ```
   
   The command output is as follows:

   ```shell
   # ChainId    ReferencedBy  ChainVersion  Status   PreferredOrder  Target                          Target   Target 
   # 900100001  1             1             SERVING  []              101000300101(SERVING-UPTODATE)  101000200101(SERVING-UPTODATE)  101000100101(SERVING-UPTODATE)
   # 900100002  1             1             SERVING  []              101000300102(SERVING-UPTODATE)  101000200102(SERVING-UPTODATE)  101000100102(SERVING-UPTODATE)
   # ...
   ```

### Deploying the FUSE Client

1. Obtain the binary file and configuration file from the compilation server.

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

2. Create a mount point.

   ```shell
   mkdir -p /3fs/stage
   ```

3. Update the **hf3fs_fuse_main_launcher.toml** configuration file.

   1. Open the **/opt/3fs/etc/hf3fs_fuse_main_launcher.toml** file.

      ```shell
      vim /opt/3fs/etc/hf3fs_fuse_main_launcher.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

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

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

4. Update the **hf3fs_fuse_main.toml** configuration file.

   1. Open the **/opt/3fs/etc/hf3fs_fuse_main.toml** file.

      ```shell
      vim /opt/3fs/etc/hf3fs_fuse_main.toml
      ```

   2. Press **i** to enter the insert mode and modify the configuration file as follows:

      ```txt
      ... 
      [mgmtd]
      mgmtd_server_addresses = ["RDMA://192.168.65.10:8000"]
      ...
      [common.monitor.reporters.monitor_collector]
      remote_ip = "192.168.65.10:10000"
      ...
      ```

   3. Press **Esc** to exit the insert mode. Type **:wq!** and press **Enter** to save the file and exit.

5. Update the configuration file to the Mgmtd node.

   ```shell
   /opt/3fs/bin/admin_cli -cfg /opt/3fs/etc/admin_cli.toml "set-config --type FUSE --file /opt/3fs/etc/hf3fs_fuse_main.toml"
   ```

6. Start the service.

   ```shell
   systemctl start hf3fs_fuse_main
   ```

7. Check the service status.

   ```shell
   systemctl status hf3fs_fuse_main
   ```
   
   ![img.png](pictures/installation_guide_7.png)

8. Check the mount point.

   ```shell
   df -h 
   ```

   The command output is as follows:

   ```txt
   # Filesystem                         Size  Used Avail Use% Mounted on 
   # ...
   # hf3fs.stage                         70T  650G   70T   1% /3fs/stage
   ```

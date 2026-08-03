# Quick Start

1. Use fio to test the concurrent read performance of 3FS on three clients.

   ```shell
   yum install fio -y
   fio -numjobs=128 -fallocate=none -iodepth=2 -ioengine=libaio -direct=1 \
       -rw=read -bs=4M --group_reporting -size=100M -time_based -runtime=3000 \
       -name=2depth_128file_4M_direct_read_bw -directory=/3fs/stage
   ```

   In the 4 MB concurrent read test, each client can achieve a bandwidth of 10 GB/s.

   ![img.png](pictures/quick_start_1.png)

2. If necessary, use USRBIO on the client to test the read and write performance of the mount directory.

   1. Set temporary library paths.

      ```shell
      export LD_LIBRARY_PATH=/usr/local/lib64:/usr/local/lib:/usr/local:/usr/lib:/usr/lib64:$LD_LIBRARY_PATH
      ```

   2. Test the USRBIO write performance.

      ```shell
      /home/fio/fio -numjobs=100 -fallocate=none -ioengine=external:/usr/lib64/hf3fs_usrbio.so -direct=1 -rw=write -bs=4M -group_reporting -filesize=500MB -nrfiles=20 -iodepth=1 -name=/3fs/stage/write_test -mountpoint=/3fs/stage -ior_depth=1
      ```
      
      The test result is as follows.
      
      ![img.png](pictures/quick_start_2.png)
      
   3. Test the USRBIO read performance.

      ````shell
      /home/fio/fio -numjobs=100 -fallocate=none -ioengine=external:/usr/lib64/hf3fs_usrbio.so -direct=1 -rw=read -bs=4M -group_reporting -filesize=500MB -nrfiles=20 -iodepth=1 -name=/3fs/stage/read_test -mountpoint=/3fs/stage -ior_depth=1
      ````
      
      The test result is as follows.

      ![img.png](pictures/quick_start_3.png)
   
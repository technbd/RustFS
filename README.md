## RustFS:

RustFS is a simple, efficient, distributed object storage system, suitable for fast replacement of MinIO and object storage scenarios for AI training and inference. At the same time, RustFS is an efficient, open-source, free object storage solution. It is 100% S3 protocol compatible and open-source software released under Apache2 license.


### RustFS Features:
- **S3 Compatible**: 100% S3 protocol compatible, excellent compatibility with big data, data lakes, backup software, image processing software, and industrial production software;
- **Distributed**: RustFS is a distributed object storage, therefore, RustFS can meet various needs;
- **Commercial-Friendly**: RustFS is 100% open-source software and released under Apache v2.0 license, therefore, RustFS is commercial-friendly;
- **Fast**: The performance of Rust development language is infinitely close to C language speed. Therefore, RustFS performance is very strong;
- **Secure**: RustFS is written in memory-safe language Rust, therefore, RustFS is 100% secure;
- **Cross-Platform**: RustFS works on Windows, macOS, and Linux;
- **Extensible**: RustFS supports custom plugins, therefore, RustFS can meet various needs;
- **Customizable**: Due to open-source characteristics, you can customize various plugins, therefore, RustFS can meet various needs;
- **Cloud-Native**: RustFS supports deployment via Docker and other methods, enabling rapid deployment in cloud-native environments.



### Prerequisites
- Operating system: recommend Linux kernel version **4.x and above**. Because versions 5.x/6.x can achieve better IO throughput and network performance.
- Memory: RustFS needs at least 2 GB
- RustFS needs time synchronization
- Disable Firewall
- RustFS strongly recommends **XFS** filesystem on storage disks.






### Download RustFS Package:

```
mkdir -p /opt/rustfs && cd /opt/rustfs

wget https://dl.rustfs.com/artifacts/rustfs/release/rustfs-linux-x86_64-musl-latest.zip

unzip rustfs-linux-x86_64-musl-latest.zip

chmod +x rustfs

cp rustfs /usr/local/bin/
```


_Check version:_
```
./rustfs -V

rustfs 1.0.0-alpha.73
```



```
./rustfs --help
```


### Configure Environment Variables: 

_Create required directories:_
```
sudo mkdir -p /opt/rustfs/data /opt/rustfs/logs /opt/rustfs/tls
sudo chmod -R 750 /opt/rustfs/data /opt/rustfs/logs
```


_Create RustFS script file on `/opt/rustfs/rustfs.sh`:_
```
#!/bin/bash

# RustFS environment variables:
export RUSTFS_ACCESS_KEY=rustfsadmin
export RUSTFS_SECRET_KEY=rustfsadmin
export RUSTFS_VOLUMES="/opt/rustfs/data"
export RUSTFS_ADDRESS=":9000"
export RUSTFS_CONSOLE_ENABLE=true
export RUST_LOG=error
export RUSTFS_OBS_LOG_DIRECTORY="/opt/rustfs/logs"


# Start RustFS with logs:
#/opt/rustfs/rustfs "$RUSTFS_VOLUMES" >> /opt/rustfs/logs/rustfs.log 2>&1

/opt/rustfs/rustfs "$RUSTFS_VOLUMES"
```


```
chmod +x rustfs.sh
```




### Start rustfs:

```
/opt/rustfs/rustfs.sh
```



### Access console:
```
http://<RUSTFS_SERVER_IP>:9001
```


---
---




## MinIO Client (Optional):

MinIO Client (`mc`) is an official command-line tool provided by MinIO for managing MinIO object storage services. `mc` can interact with MinIO, Amazon S3, and other S3-compatible object storage services, providing a simple and efficient way to manage data in object storage services. Since MinIO is S3-compatible, `mc` can also be used **to manage RustFS objects**.


### Download `mc` tool:
```
curl -O https://dl.min.io/client/mc/release/linux-amd64/mc

chmod +x mc
```


```
./mc -v
```


_`mc alias` command to configure an alias:_
```
./mc alias set local http://192.168.10.190:9000 rustfsadmin rustfsadmin123
./mc alias set rustfs http://192.168.10.190:9000 rustfsadmin rustfsadmin123
```


```
./mc alias list
```



### Create Bucket:

_To create a bucket: (`local` and `rustfs` are just alias names in the `mc`)_
```
./mc mb local/mybucket

./mc mb rustfs/mybucket1
```


_To list all buckets under the current rustfs/local instance:_
```
./mc ls local

[2025-12-21 06:20:07 UTC]     0B mybucket/
[2025-12-21 06:20:12 UTC]     0B mybucket1/
```


```
./mc ls rustfs

[2025-12-21 06:20:07 UTC]     0B mybucket/
[2025-12-21 06:20:12 UTC]     0B mybucket1/
```



### Upload File to Bucket: 

```
./mc cp <file_name> local/bucket_name

./mc cp /home/idea/kong/httproute.yaml local/mybucket
```



### List objects in Bucket:

_List objects again:_
```
./mc ls local/mybucket

[2025-12-21 06:25:36 UTC]   763B STANDARD httproute.yaml
```


```
./mc ls rustfs/mybucket1
```



### Delete File in Bucket:

```
./mc rm local/bucket_name/<file_name>

./mc rm local/mybucket/httproute.yaml
```




### Delete Bucket: 

_To delete a bucket:_
```
./mc rb local/mybucket

./mc rb rustfs/mybucket1
```





### Ref:
- [RustFS](https://docs.rustfs.com/installation/linux/)
- [RustFS single-node single-disk](https://docs.rustfs.com/installation/linux/single-node-single-disk.html)
- [github.com | rustfs](https://github.com/rustfs/rustfs)
- [MinIO Client (mc)](https://docs.rustfs.com/developer/mc.html)







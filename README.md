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



### Ref:
- [RustFS](https://docs.rustfs.com/installation/linux/)
- [RustFS single-node single-disk](https://docs.rustfs.com/installation/linux/single-node-single-disk.html)
- [github.com | rustfs](https://github.com/rustfs/rustfs)







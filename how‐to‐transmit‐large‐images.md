### 场景
- 我需要将容器镜像从公司的镜像仓库传输到客户服务器上
- 容器镜像非常大，有20G以上，每次传输都花费半天时间，浪费很多工时
- 容器镜像大部分内容变化不大，业务增量更新的部分并不多

使用增量的方式，可以减少90%的传输量

### 准备工作
客户侧
- 将image-transmit工具传输到客户服务器上(无任何依赖，如果客户要求严格，可以每次使用时传上去，用完删除即可，其实工具代码是开源的，根本无须担心）
- 创建一个data目录，然后创建一个cfg.yaml配置文件(全部使用默认值即可) 

本地侧 
- 在公司找一台电脑，可以连接到公司的镜像仓库，根据操作系统类型下载对应的image-transmit工具版本
- 创建一个data目录，然后创建一个cfg.yaml配置文件，将公司镜像仓库的地址和信息配置上去

### 第一次传输
在本地电脑上执行:
```
./image-transmit -src=repo <<EOF
hub.mydomain.com/public/demo:v1
EOF
```
这样会在本地data目录下创建一个demo:v1镜像的全量压缩包和对应的meta.yaml文件，将这两个文件发送到客户侧。

在客户侧服务器上执行：
```
./image-transmit -dst=docker -img=data/20240615/img_full_202406151605_meta.yaml
```
这样就可以把整个镜像导入到现场客户侧服务器的docker上了，执行docker images来确认

### 第N次传输
从第2次传输开始，就可以使用增量传输方式来大幅降低传输量。

在本地电脑上执行:
```
./image-transmit -src=repo -inc=./data/20240615/img_full_202406151605_meta.yaml <<EOF
hub.mydomain.com/public/demo:v2
EOF
```
这样只会导出增量变更的部分并做成压缩包，将这两个文件发送到客户侧电脑。

在客户侧服务器上执行的命令是相同的：
```
./image-transmit -dst=docker -img=data/20240615/img_incr_202406151610_meta.yaml
```
这样就可以增量的把镜像导入到现场客户侧服务器上了







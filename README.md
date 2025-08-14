# go-minio-wrapper

一个用于简化 MinIO 操作的 Go 语言封装库。

## 功能简介

- 创建/删除存储桶
- 检查对象是否存在
- 列举对象（支持前缀和正则过滤）
- 上传/下载对象
- 删除对象或文件夹
- 获取对象的预签名下载/上传链接
- 新建文件夹（伪目录）

## 安装

将 `minio-wrapper.go` 文件添加到你的项目中。

## 使用示例

```go
import (
    "your_project/minio_wrapper"
)

client := minio_wrapper.NewMinioClient(
    "localhost:9001",
    &minio_wrapper.MinioOptions{
        Creds:  minio_wrapper.NewCredentials("minioadmin", "minioapass", ""),
        Secure: false,
    },
)

// 创建存储桶
err := client.CreateBucketIfNotExists("test-bucket")
if err != nil {
    panic(err)
}

// 上传对象
// ...
```

## API 说明

- `NewMinioClient(endpoint string, opts *MinioOptions) *MinioClient`
- `SetLogger(loggerFunc func(string, ...interface{}))`
- `CreateBucketIfNotExists(bucketName string) error`
- `IsObjectExist(bucketName, objectName string) (bool, error)`
- `ListObjects(bucketName string, folderName *string, omitRegexes []string) ([]ObjectInfo, error)`
- `RemoveObject(bucketName, objectName string) error`
- `DeleteBucket(bucketName string) error`
- `ClearBucket(bucketName string) error`
- `ClearAndDeleteBucket(bucketName string) error`
- `GetObjectBytes(bucketName, objectName string) ([]byte, error)`
- `NewFolderInBucket(bucketName, folderName string) error`
- `GetObjectURL(bucketName, objectName string) (string, error)`
- `PresignedPutObject(bucketName, objectName string, expiry time.Duration) (string, error)`

## 许可证

MIT

## 通过快照的方式迁移索引数据（没有实时要求，对数据要求不高的，可以用这个方式）
`1、两边都要做的操作 \
#源集群配置repo： \
PUT _snapshot/s3_repository \
{ \
  "type": "s3", \
  "settings": { \
    "bucket": "es-backup", \
    "base_path": "es-upg-prod", \
    "endpoint": "192.168.0.1:8060", \
    "access_key": "1111111111111", \
    "secret_key": "11111111111111", \
    "protocol": "http", \
    "max_restore_bytes_per_sec": "200mb", \
    "max_snapshot_bytes_per_sec": "200mb" \
  } \
} \
 \
#目标集群配置repo： \
PUT _snapshot/s3_repository \
{ \
  "type": "s3", \
  "settings": { \
    "bucket": "es-backup", \
    "base_path": "es-upg-prod", \
    "endpoint": "192.168.0.1:8060", \
    "access_key": "111111111111", \
    "secret_key": "1111111111111111", \
    "protocol": "http", \
    "max_restore_bytes_per_sec": "200mb", \
    "max_snapshot_bytes_per_sec": "200mb", \
    "readonly": true \
  } \
} \
#根据实际情况修改 \`

`是实话实说`
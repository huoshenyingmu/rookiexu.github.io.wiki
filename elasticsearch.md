## 1、通过快照的方式迁移索引数据（没有实时要求，对数据要求不高的，可以用这个方式）
1、两边都要做的操作 \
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
_**#根据实际情况修改**_ \

2、源集群操作 \ \
1、检查s3存储是否挂载了 \
GET /_snapshot/s3_repository \
GET /_snapshot/s3_repository/_all \

2、开始执行快照 \
PUT /_snapshot/s3_repository/omc_index_backup?wait_for_completion=false \
{ \
  "indices": "push_realtime_v2", \
  "ignore_unavailable": false, \
  "include_global_state": true \
} \
参数： \
omc_index_backup：快照的名称，根据实际修改 \
indices：需要备份的索引名称，可以单个索引，也可以多个索引："indesx-1,index-2,index-3" \
ignore_unavailable：如果设为true，不存在的索引会被忽略 \
include_global_state：是否备份集群全局状态 \
wait_for_completion：异步执行，不等待完成立即返回 \

3、查看快照进度 \
GET /_snapshot/s3_repository/omc_index_backup/_status \

4、增了备份，和执行快照一样，只要把快照名称跟换就行了，会增量添加索引新增的数据 \
PUT /_snapshot/s3_repository/omc_index_backup?wait_for_completion=false \
{ \
  "indices": "push_realtime_v2", \
  "ignore_unavailable": false, \
  "include_global_state": true \
} \

3、目的集群操作 \
1、检查s3存储是否挂载了 \
GET /_snapshot/s3_repository \
GET /_snapshot/s3_repository/_all \

2、恢复快照数据 \
POST /_snapshot/s3_repository/omc_index_backup-1/_restore?wait_for_completion=false \
{ \
  "indices": "push_realtime_v2", \
  "ignore_unavailable": false, \
  "include_global_state": false, \
  "include_aliases": true \
} \

3、查看快照恢复情况 \
GET /_cat/recovery?h=index,shard,time,stage,files_percent,bytes_percent,bytes_recovered,bytes_total&v=true&active_only=true&bytes=gb&s=index,shard \
输出参数： \
h= 指定要显示的列 \
bytes=gb 自动将字节转换为GB单位 \
s= 按索引和分片排序 \
index    索引名称 \
shard    分片编号 \
time    恢复耗时 \
stage    当前阶段 \
files_percent    文件恢复进度 \
bytes_percent    数据恢复进度 \
bytes_recovered    已恢复数据量(GB) \
bytes_total    总数据量(GB) \

4、查看集群状态 \
GET /_cluster/health \

## 2、给有索引白名单es集群添加白名单索引
1、查看已有白名单索引 \
GET /_cluster/settings?include_defaults=true&filter_path=persistent.action.auto_create_index \

2、复制已有的内容，在添加要添加的内容 \
PUT /_cluster/settings \
{ \
  "persistent": { \
    "action.auto_create_index": "inde-2*,inde-3*,inde4*" \
  } \
} \
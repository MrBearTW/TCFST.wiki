# HBase 筆記

## NoSQL類型
|類型|實例|
|:---:|--|--|
|文件儲存|mongoDB|
|圖型儲存(路徑式)|FlockDB|
|KeyValue儲存|HBase Cassandra|

## CAP
資料庫的特性選擇<br />
三選二<br />
分散式依定要選3，1和2互斥，只能選一種<br />
1.Consistency(一致性)<br />
2.Availability(可用性)<br />
3.Partition Tolerance(分散式)<br />

|一致性|可用性|分散式|類別|實例|
|:---:|--|--|--|--|
|V|V||RDBMS|傳統式資料庫|
|V||V|NoSQL|HBase|
||V|V|NoSQL|Cassandra|

##
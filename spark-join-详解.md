```scala
val customers1 = spark.createDataFrame(
  sc.parallelize(Seq(
    Row(1, "harbor"),
    Row(2, "mr.wu"),
    Row(2, "mr.wu bak"),
    Row(3, "babaozhou")
  )),
  schema = StructType(
    Array[StructField](
      StructField("cid", IntegerType),
      StructField("name", StringType)
    ))
)

val orders = spark.createDataFrame(
  sc.parallelize(Seq(
    Row(1, 1, 50.0d),
    Row(2, 2, 10d),
    Row(3, 2, 10d),
    Row(4, 2, 10d),
    Row(5, 1000, 19d)
  )), schema = StructType(
    Array[StructField](
      StructField("oid", IntegerType),
      StructField("cid", IntegerType),
      StructField("amount", DoubleType)
    ))
)
```

# inner join   
inner join 相当于把两边 key 都存在的都拿出来，取交集，然后把满足 key 的记录的都取出来，进行合并,排列组合，存在1对多的情况
```python
keys1 = tables1.keys()  
keys2 = tables2.keys()  
keys = keys1.intersection( keys2)  
for k1 in keys:  
    values1 = tables1.get(k1, []) # 返回的是数组  
    values2 = tables2.get(k1, []) # 返回的是数组  
    for v1 in values1:  
        for v2 in values2:  
            v1 + v2  
```
```scala
scala> val innerJoinRes = orders.join(customers, Seq("cid"))
innerJoinRes: org.apache.spark.sql.DataFrame = [cid: int, oid: int ... 2 more fields]

scala> innerJoinRes.show()
+---+---+------+---------+
|cid|oid|amount|     name|
+---+---+------+---------+
|  1|  1|  50.0|   harbor|
|  2|  2|  10.0|    mr.wu|
|  2|  2|  10.0|mr.wu bak|
|  2|  3|  10.0|    mr.wu|
|  2|  3|  10.0|mr.wu bak|
|  2|  4|  10.0|    mr.wu|
|  2|  4|  10.0|mr.wu bak|
+---+---+------+---------+

``` 
 
# outer join               
outer join 相当于把两边 key 都存在的都拿出来，取并集，然后逐表取记录，没有就用 null 填充字段  
```python
keys1 = tables1.keys()  
keys2 = tables2.keys()  
keys = keys1.union( keys2)  
for k1 in keys:  
    values1 = tables1.get(k1, []) if tables1.contains(k1) else null  
    values2 = tables2.get(k1, []) if tables2.contains(k1) else null  
    if values1 == null:  
        for v2 in values2:  
            null + v2  
        return  
        
    if values2 == null:  
        for v1 in values1:  
            v1 + null  
        return   
    
    # 不可能同时 null  
    for v1 in values1:  
        for v2 in values2:  
            v1 + v2  
```
```scala
scala> val outerJoinRes = orders.join(customers1, Seq("cid"), "outer")
outerJoinRes: org.apache.spark.sql.DataFrame = [cid: int, oid: int ... 2 more fields]

scala> outerJoinRes.show()
+----+----+------+---------+
| cid| oid|amount|     name|
+----+----+------+---------+
|   1|   1|  50.0|   harbor|
|   3|null|  null|babaozhou|
|1000|   5|  19.0|     null|
|   2|   2|  10.0|    mr.wu|
|   2|   2|  10.0|mr.wu bak|
|   2|   3|  10.0|    mr.wu|
|   2|   3|  10.0|mr.wu bak|
|   2|   4|  10.0|    mr.wu|
|   2|   4|  10.0|mr.wu bak|
+----+----+------+---------+
```            
            
# left join   
tables1.leftjoin(tables2)            
left join 相当于把左表 tables1 key 都存在的都拿出来，然后逐表取记录，没有就用 null 填充字段  
注：在某些统计的情况下，如果右表有重复记录，链接之后不希望左表的记录数扩张，需要对右表做去重处理  
```python
keys = tables1.keys()  
for k1 in keys:  
    values1 = tables1.get(k1， [impossible]) # 左表不可能没有记录  
    values2 = tables2.get(k1, []) if tables2.contains(k1) else null  
  
    if values2 == null:  
        for v1 in values1:  
            v1 + null  
        return   
      
    # 不可能同时 null  
    for v1 in values1:  
        for v2 in values2:  
            v1 + v2  
``` 
```scala
scala> val rightJoinRes = orders.join(customers1, Seq("cid"), "right")
rightJoinRes: org.apache.spark.sql.DataFrame = [cid: int, oid: int ... 2 more fields]

scala> rightJoinRes.show()
+---+----+------+---------+
|cid| oid|amount|     name|
+---+----+------+---------+
|  1|   1|  50.0|   harbor|
|  3|null|  null|babaozhou|
|  2|   2|  10.0|    mr.wu|
|  2|   3|  10.0|    mr.wu|
|  2|   4|  10.0|    mr.wu|
|  2|   2|  10.0|mr.wu bak|
|  2|   3|  10.0|mr.wu bak|
|  2|   4|  10.0|mr.wu bak|
+---+----+------+---------+
```
 
# right join   
tables1.rightjoin(tables2)            
right join 相当于把右表 tables2 key 都存在的都拿出来，然后逐表取记录，没有就用 null 填充字段  
注：在某些统计的情况下，如果左表有重复记录，链接之后不希望右表的记录数扩张，需要对左表做去重处理  
```python
keys = tables2.keys()  
for k1 in keys:  
    values1 = tables1.get(k1, []) if tables1.contains(k1) else null  
    values2 = tables2.get(k1， [impossible]) # 右表不可能没有记录  
  
    if values1 == null:  
        for v2 in values2:  
            null + v2  
        return   
      
    # 不可能同时 null
    for v1 in values1:
        for v2 in values2:
            v1 + v2
```
```scala
scala> val rightJoinRes = orders.join(customers1, Seq("cid"), "right")
rightJoinRes: org.apache.spark.sql.DataFrame = [cid: int, oid: int ... 2 more fields]

scala> rightJoinRes.show()
+---+----+------+---------+
|cid| oid|amount|     name|
+---+----+------+---------+
|  1|   1|  50.0|   harbor|
|  3|null|  null|babaozhou|
|  2|   2|  10.0|    mr.wu|
|  2|   3|  10.0|    mr.wu|
|  2|   4|  10.0|    mr.wu|
|  2|   2|  10.0|mr.wu bak|
|  2|   3|  10.0|mr.wu bak|
|  2|   4|  10.0|mr.wu bak|
+---+----+------+---------+
```            
 
# left semi  
tables1.leftSemiJoin(tables2)            
left semi join 相当于把两边 key 都存在的都拿出来，取交集，然后只在左表选记录，右表相当于作为过滤条件
```python
keys1 = tables1.keys()
keys2 = tables2.keys()
keys = keys1.intersection(keys2)
for k1 in keys:
    values1 = tables1.get(k1， [impossible]) # 右表不可能没有记录
  
    for v1 in values1:
        v1
```
```scala
scala> val leftSemiRes1 = orders.join(customers1, Seq("cid"), "left_semi")
leftSemiRes1: org.apache.spark.sql.DataFrame = [cid: int, oid: int ... 1 more field]

scala> leftSemiRes1.show()
+---+---+------+
|cid|oid|amount|
+---+---+------+
|  1|  1|  50.0|
|  2|  2|  10.0|
|  2|  3|  10.0|
|  2|  4|  10.0|
+---+---+------+

scala> val leftSemiRes2 = customers1.join(orders, Seq("cid"), "left_semi")
leftSemiRes2: org.apache.spark.sql.DataFrame = [cid: int, name: string]

scala> leftSemiRes2.show()
+---+---------+
|cid|     name|
+---+---------+
|  1|   harbor|
|  2|    mr.wu|
|  2|mr.wu bak|
+---+---------+
```

# left anti  
tables1.leftAntiJoin(tables2)            
left semi join 相当于左边的表 key 和右边的表 key 做差集，然后只在左表选取记录
```python
keys1 = tables1.keys()
keys2 = tables2.keys()
keys = keys1.substract(keys2)
for k1 in keys:
    values1 = tables1.get(k1， [impossible]) # 右表不可能没有记录
  
    for v1 in values1:
        v1
```
```scala
scala> val leftAntiRes1 = orders.join(customers1, Seq("cid"), "left_anti")
leftAntiRes1: org.apache.spark.sql.DataFrame = [cid: int, oid: int ... 1 more field]

scala> leftAntiRes1.show()
+----+---+------+
| cid|oid|amount|
+----+---+------+
|1000|  5|  19.0|
+----+---+------+

scala> val leftAntiRes2 = customers1.join(orders, Seq("cid"), "left_anti")
leftAntiRes2: org.apache.spark.sql.DataFrame = [cid: int, name: string]

scala> leftAntiRes2.show()
+---+---------+
|cid|     name|
+---+---------+
|  3|babaozhou|
+---+---------+
```
---
转载整理自  
[1]: [spark2.x: dataframe 的 join 方法详解](https://tellyouwhat.cn/p/spark2.x-dataframe-join-explained/#toc-heading-14)  
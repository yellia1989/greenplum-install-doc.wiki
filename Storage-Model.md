Storage Model暂时直译存储模式吧，提供类似于mysql里的存储引擎的作用。
本文主要探讨的内容如下：
1. 存储模式的类型和它们各自的使用场景
2. 针对10W，100W，500W，1000W数据，测试采用不同的存储模式所占用的空间大小，并和mysql做对比。

# 存储模式的类型和它们各自的使用场景
1. Heap Storage
  默认的存储模式，对于数据量不多的，支持增删改查的表比较合适  
2. Append-Optimized Storage
  针对查询做了优化，适用于large table，对需要经常更新的表不能选用此选项，主要用于数据分析。
## Storage Orientation Model
  分为Row-Orientation Model，Column-Orientation Model两种，更进一步指定表中的每一行采用的存储模式。  
1. Row-Orientation Model
   当行中的很多列都需要在查询中使用到的时候采用
2. Column-Orientation Model
   当行中列只有很少一部分需要用到的时候采用，只能在Append-Optimized Storage上采用。
## Compression
   压缩，只针对append-Optimized Storage

# 测试数据
```
CREATE TABLE test10w.add_item_append_10w (
    _rid integer,
    "time" timestamp without time zone,
    logymd text,
    loghms text,
    roleid bigint,
    zoneid integer,
    usercreatetime timestamp without time zone,
    usercreateymd text,
    usercreatehms text,
    moneytotal double precision,
    activedays integer,
    viplevel integer,
    country text,
    ostype integer,
    operate text,
    baseid integer,
    add_num integer,
    cur_num integer
)
WITH (appendonly='true')
DISTRIBUTED BY (_rid)
```
|数据量行数|Heap Storage|Append-Optimized Storage(row)|Append-Optimized Storage(row)
|-|-|-|-|
|10w||||
|100w||||
|500w||||
|1000w||||
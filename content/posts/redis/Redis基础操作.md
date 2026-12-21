---
title: "Redis基础操作"
date: 2020-03-22
draft: false
# description: ""
categories: ["文章"]
tags: ["Redis"]
description: "技术文章与实践记录。"
---
非关系型数据库，key-value的形式

key的类型只能是string字符串，值的类型为五种：字符串，列表，集合，散列表，有序集合（String，list，set，hash，zset）

## 数据类型
value的类型

#### String
字符串、整数、浮点数：对整个字符串或字符串其中一部分进行操作，或者对整数和浮点数进行自增自减操作

#### List
列表：从两端压入或弹出元素，对单个或多个元素进行修剪

#### set
无序集合：添加、获取、移除单个元素，检查一个元素是否存在于集合中，计算交集，并集，差集。从集合中随机获取元素

Hash

哈希(包含键值对的无序散列表)：添加、删除、获取单个键值对，获取所有的键值对，检查某个键是否存在

Zset

有序集合：添加，获取、移除元素，根据分值范围或者成员来获取元素，计算一个键的排名

### 操作
### String
```bash
127.0.0.1:6379> set hello nihao
OK
127.0.0.1:6379> get hello
"nihao"
127.0.0.1:6379> del hello
(integer) 1
127.0.0.1:6379> get hello
(nil)
127.0.0.1:6379> 
```

### List
```bash
127.0.0.1:6379> rpush lisk item
(integer) 1
127.0.0.1:6379> rpush lisk item2
(integer) 2
127.0.0.1:6379> rpush lisk item3
(integer) 3
127.0.0.1:6379> lrange lisk 0 -1
1) "item"
2) "item2"
3) "item3"
127.0.0.1:6379> lindex lisk 1
"item2"
127.0.0.1:6379> lpop lisk
"item"
127.0.0.1:6379> lrange lisk 0 -1
1) "item2"
2) "item3"
127.0.0.1:6379> 
```

### Set
```bash
127.0.0.1:6379> sadd setk item
(integer) 1
127.0.0.1:6379> sadd setk item1
(integer) 1
127.0.0.1:6379> sadd setk item2
(integer) 1
127.0.0.1:6379> sadd setk item3
(integer) 1
127.0.0.1:6379> sadd setk item
(integer) 0											// set 不重复

127.0.0.1:6379> smembers setk
1) "item1"
2) "item3"
3) "item2"
4) "item"

//判断集合中是否有指定元素
127.0.0.1:6379> sismember setk item4
(integer) 0
127.0.0.1:6379> sismember setk item
(integer) 1

//删除集合中的某个元素
127.0.0.1:6379> srem setk item2
(integer) 1
127.0.0.1:6379> srem setk item2
(integer) 0
127.0.0.1:6379> smembers setk
1) "item1"
2) "item"
3) "item3"
```

### Hash
```bash
// hash键值对不重复，键
127.0.0.1:6379> hset hashk sk1 value1
(integer) 1
127.0.0.1:6379> hset hashk sk2 value2
(integer) 1
127.0.0.1:6379> hset hashk sk3 value3
127.0.0.1:6379> hset hashk sk1 value1
(integer) 0
127.0.0.1:6379> hset hashk sk3 value1
(integer) 0

127.0.0.1:6379> hgetall hashk
1) "sk1"
2) "value1"
3) "sk2"
4) "value2"
5) "sk3"
6) "value3"

127.0.0.1:6379> hdel hashk sk2
(integer) 1
127.0.0.1:6379> hdel hashk sk2
(integer) 0

127.0.0.1:6379> hget hashk sk1
"value1"

127.0.0.1:6379> hgetall hashk
1) "sk1"
2) "value1"
3) "sk3"
4) "value1"
```

### Zset
```bash
127.0.0.1:6379> zadd zetk 100 member
(integer) 1
127.0.0.1:6379> zadd zetk 99 member2
(integer) 1
127.0.0.1:6379> zadd zetk 50 member3
(integer) 1
127.0.0.1:6379> zadd zetk 40 member3  //更新member3
(integer) 0

127.0.0.1:6379> zrange zetk 0 -1 withscores
1) "member3"
2) "40"
3) "member2"
4) "99"
5) "member"
6) "100"

127.0.0.1:6379> zrangebyscore zetk 0 90 withscores
1) "member3"
2) "40"

127.0.0.1:6379> zrem zetk member
(integer) 1
127.0.0.1:6379> zrem zetk member
(integer) 0

127.0.0.1:6379> zrange zetk 0 -1 withscores
1) "member3"
2) "40"
3) "member2"
4) "99"
```

## 使用场景
### 计数器
使用String进行自增自减，实现计数器功能，redis是内存型数据库，读写非常快，适合频繁读写的场景

### 缓存
热点数据放在内存中，设置最大内存的使用量和淘汰策略来保证缓存的命中率

### 查找表
例如DNS记录就很适合使用Redis进行存储

和缓存相似，利用快速查找特性，但查找表 不能失效，这点缓存不行

### 消息队列
List是双向链表，通过lpush和rpop写入和读取消息

最好还是专业的消息队列中间件，Kafka和RocketMQ等

### 会话缓存
使用Redis来统一存储多台应用服务器的会话信息

### 分布式锁的实现
使用redis自带的setnx命令实现分布式锁，除子之外，还可以使用redLick，

使用Redisson

### 其他
set实现交集并集等，共同好友等功能

Zset实现有序操作，从而实现排行榜功能

## Redis和Memcached
memcached只支持字符串

不支持持久化

不支持分布式

## 数据淘汰策略
**volatile-lru：从已设置过期时间的数据集中 挑选最近最少使用的数据淘汰 **

volatile-ttl：从已设置过期时间的数据集中 挑选将要过期的数据淘汰

volatile-random：从已设置过期时间的数据集中 任意淘汰

allkeys-lru：从所有数据集中  挑选最近最少使用的数据淘汰

allkeys-random：从所有数据集中 任意淘汰

noeviction：不做任何数据淘汰

## 持久化
保证数据断电后不会丢失

### RDB持久化
快照的形式：将某个时间点的所有数据存放到硬盘上

出现故障会丢失最后一次快照后的数据

数据量大的话，保存一次快照的时间会很长

### AOF持久化
持续追加：将写命令添加到AOF(Apply Only File)文件的末尾

1. 每个命令都同步---严重降低性能
2. 每秒同步一次---比较合适，几乎对性能没有影响
3. 操作系统来决定---几乎没有提升

AOF增大，AOF重写，去除冗余写命令

## 事务
### 使用multi和exec命令将事务操作包起来
## 复制
通过使用slave of host port 命令使一个服务器成为另一个服务器的从服务器

一个从服务器只有一个主服务器，不支持主主复制

### 连接过程
1. 主服务器创建快照文件，发送给从服务器，并在发送的同时使用缓存区记录执行的写命令，快照文件发送完毕后，开始向从服务器发送缓存区内的写命令
2. 从服务器删除所有旧数据，载入主服务器的快照文件，之后服务器开始接受写命令
3. 主服务器每执行一次写命令，就向从服务器发送相同的写命令



### 主从链
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2024/png/22914514/1720105916743-ab2636cd-a553-412f-b7c7-005f336bf1bf.png)

## 哨兵Sentinel
监听集群中的服务器，在主服务器下线时，自动从服务器中选举出新的主服务器

## 分片
<font style="color:rgb(44, 62, 80);">分片是将数据划分为多个部分的方法，可以将数据存储到多台机器里面，这种方法在解决某些问题时可以获得线性级别的性能提升。</font>

+ 范围分片
+ 哈希分片





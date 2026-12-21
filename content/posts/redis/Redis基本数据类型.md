---
title: "Redis基本数据类型"
date: 2020-03-18
draft: false
# description: ""
categories: ["文章"]
tags: ["Redis"]
description: "技术文章与实践记录。"
---

### 1. NoSql
NoSql = not only sql

关系型数据库：列　+　行，同一个表下数据的结构是一样的。

非关系型数据库：数据存储没有固定的格式，可以横向扩展。

### 2. Redis是什么?
Redis = Remote Dictionary Servier， 远程字典服务

<font style="color:rgb(62, 62, 62);">是一个开源的使用ANSI C语言编写、支持网络、可基于内存亦可持久化的日志型、Key-Value数据库，并提供多种语言的API</font>

<font style="color:rgb(62, 62, 62);"></font>

<font style="color:rgb(62, 62, 62);">与memcached一样，为了保证效率，数据都是缓存在内存中。区别的是redis会周期性的把更新的数据写入磁盘或者把修改操作写入追加的记录文件，并且在此基础上实现了master-slave(主从)同步。</font>

#### 连接redis
```shell
src/redis-cli -h <hostname> -p <port> [-c]
# <hostname>:redis实例的连接地址
# <port>: redis实例的端口号，端口号默认为6379，也可以自定义端口号
# -c 启用集群模式；只有当Redis实例为集群架构，且需要使用直连地址连接时，才需要加上-c
```

```shell
[root@VM-0-15-centos ~]# redis-cli -h localhost -p 6379
localhost:6379> AUTH zengy123456				# AUTH <password>:执行命令完成密码验证（如果有密码的话）
OK
localhost:6379> 
```

### 3. redis五大基本类型
Redis是个开源、内存存储的数据结构服务器，可用作数据库，高速缓存和消息队列代理。



<font style="color:rgb(62, 62, 62);">它支持字符串、哈希表、列表、集合、有序集合，位图，hyperloglogs等数据类型。内置复制、Lua脚本、LRU收回、事务以及不同级别磁盘持久化功能，同时通过Redis Sentinel提供高可用，通过Redis Cluster提供自动分区。</font>

#### 3.1 String
> 1. String类型是redis最基础的数据结构，使用最频繁。
> 2. String类型的值最大能存储512MB。
>

##### 应用场景
1. 缓存功能：<font style="color:rgb(62, 62, 62);">利用redis作为缓存，配合其它数据库作为存储层，利用redis支持高并发的特点，可以大大加快系统的读写速度、以及降低后端数据库的压力。</font>
2. <font style="color:rgb(62, 62, 62);">计数器：使用redis作为实时计数器，可以快速实现计数和查询功能。而且最终的数据结果可以按照特定的时间落地到数据或其他存储介质中持久化。</font>
3. <font style="color:rgb(62, 62, 62);">统计多单位的数量：例如：uid：gongming   count：0   根据不同的uid更新count数量</font>
4. <font style="color:rgb(62, 62, 62);">共享用户session（token）：用户重新刷新一次界面，可能需要访问一下数据进行重新登录，或者访问页面缓存cookie，这两种方式做有一定弊端，1）每次都重新登录效率低下 2）cookie保存在客户端，有安全隐患。这时可以利用redis将用户的session集中管理，在这种模式只需要保证redis的高可用，每次用户session的更新和获取都可以快速完成。大大提高效率。</font>

---

> 参考转载：<!-- 这是一个链接，标题为：https://mp.weixin.qq.com/s/7ct-mvSIaT3o4-tsMaKRWA -->
[https://mp.weixin.qq.com/s/7ct-mvSIaT3o4-tsMaKRWA](https://mp.weixin.qq.com/s/7ct-mvSIaT3o4-tsMaKRWA)
>

#### 3.2 List （列表）
> 1. list类型用来存储多个有序的字符串，列表中的每个字符看做一个元素。
> 2. <font style="color:rgb(51, 51, 51);">redis的list支持存储2^32次方-1个元素。</font>
> 3. <font style="color:rgb(51, 51, 51);">redis可以从列表的两端进行插入（push）和弹出（pop），支持读取指定范围的元素集，或者读取指定下标的元素等操作。是一种比较灵活的链表数据结构，可以充当队列或者栈。</font>
> 4. <font style="color:rgb(51, 51, 51);">redis列表是链表型的数据结构，元素有序，而且列表中的元素是可以重复的。</font>
>

```shell
# 插入值到列表（左边压入列表）
localhost:6379> lpush animal dog
(integer) 1
localhost:6379> lpush animal cat
(integer) 2
localhost:6379> lpush animal duck
(integer) 3
# 遍历列表中的元素
localhost:6379> lrange animal 0 3
1) "duck"
2) "cat"
3) "dog"
# 查看列表长度
localhost:6379> llen animal
(integer) 3
# 弹出元素（右边弹出） 
localhost:6379> rpop animal
"dog"
localhost:6379> rpop animal
"cat"
localhost:6379> rpop animal
"duck"
```

> 还有其他命令：<!-- 这是一个链接，标题为：https://www.runoob.com/redis/redis-lists.html -->
[https://www.runoob.com/redis/redis-lists.html](https://www.runoob.com/redis/redis-lists.html)
>

##### 应用场景
1. 消息队列：redis的链表结构，可以轻松实现阻塞队列，使用左进右出的命令组来实现队列的设计。<font style="color:rgb(62, 62, 62);">比如：数据的生产者可以通过Lpush命令从左边插入数据，多个数据消费者，可以使用BRpop命令阻塞的“抢”列表尾部的数据。</font>

> <font style="color:rgb(62, 62, 62);">BRpop:</font><font style="color:rgb(51, 51, 51);">移出并获取列表的第一个元素， 如果列表没有元素会阻塞列表直到等待超时或发现可弹出元素为止.</font>
>

2. <font style="color:rgb(62, 62, 62);">文章列表或者数据分页的应用。比如，我们常用的博客网站的文章列表，当用户量越来越大的时候，而且每一位用户都有自己的文章列表，而且文章较多的时候，都需要分页展示，只是可以考虑使用redis的列表，列表不但有序同时还支持按照范围获取元素，可以完美解决分页查询功能。提高查询效率。</font>

#### 3.3 Set （集合）
> 1. <font style="color:rgb(51, 51, 51);">redis集合（set）类型和list列表类型类似，都可以用来存储多个字符串元素的集合。</font>
> 2. <font style="color:rgb(51, 51, 51);">但是和list不同的是set集合当中不允许重复的元素。而且set集合当中元素是没有顺序的，不存在元素下标。</font>
> 3. <font style="color:rgb(51, 51, 51);">set类型是使用哈希表构造的，复杂度为O(1)，它支持集合内的增删改查，并且支持集合间的交集、并集、差集操作。可以利用这些集合操作，解决程序开发过程当中很多数据集合间的问题。</font>
>

```shell
localhost:6379> sadd book java
(integer) 1
localhost:6379> sadd book go
(integer) 1
localhost:6379> sadd book python
(integer) 1
localhost:6379> sadd book python
(integer) 0
localhost:6379> smembers book					#查看集合内元素，没有重复元素，且没有顺序
1) "python"
2) "go"
3) "java"
localhost:6379> 
```

```shell
# scard key	 获取集合元素个数
# sdiff key1[key2]	 返回第一个集合和其他集合之间的差异
localhost:6379> sadd lang java
(integer) 1
localhost:6379> sadd lang c
(integer) 1
localhost:6379> sadd lang c++
(integer) 1
localhost:6379> sdiff book lang
1) "go"
2) "python"
localhost:6379> 
# sinsert key1 [key2] 返回给定所有集合的交集
# sunion key1 [key2] 返回所有给定集合的并集
```

> 其他命令：<!-- 这是一个链接，标题为：https://www.runoob.com/redis/redis-sets.html -->
[https://www.runoob.com/redis/redis-sets.html](https://www.runoob.com/redis/redis-sets.html)
>

##### 应用场景
1. 标签：比如博客网站常常使用的兴趣标签，把一个个有着相同爱好，关注类似内容的用户利用一个标签把他们进行归并。
2. <font style="color:rgb(62, 62, 62);">共同好友功能，共同喜好，或者可以引申到二度好友之类的扩展应用。</font>
3. <font style="color:rgb(62, 62, 62);">统计网站的独立IP。利用set集合当中元素不唯一性，可以快速实时统计访问网站的独立IP。</font>

> <font style="color:rgb(62, 62, 62);">set的底层结构相对复杂，使用了intset和hashtable两种数据结构存储，intset可理解为数组。</font>
>

#### 3.4 sorted set （有序集合）
> redis有序集合也是集合类型的一种，所以它保留了集合元素不能重复的的特性，但是，有序集合给每个元素设置了一个分数，利用该分数作为排序的依据。(分数可以重复)
>

```shell
localhost:6379> zadd class 1 math
(integer) 1
localhost:6379> zadd class 2 history
(integer) 1
localhost:6379> zadd class 3 compute
(integer) 1
localhost:6379> zadd class 3 english
(integer) 1
localhost:6379> zrange class 0 10
1) "math"
2) "history"
3) "compute"
4) "english"
```

> 更多命令：<!-- 这是一个链接，标题为：https://www.runoob.com/redis/redis-sorted-sets.html -->
[https://www.runoob.com/redis/redis-sorted-sets.html](https://www.runoob.com/redis/redis-sorted-sets.html)
>

##### 应用场景
1. 排行榜：有序集合经典使用场景。例如视频网站需要对用户上传的视频做排行榜，榜单维护可能是多方面：按照时间、按照播放量、按照获得的点赞数等。（按分值排序）
2. sorted set做带权重的队列，比如普通消息的score为1，重要消息的score为2，然后工作线程可以按score的倒叙来获取工作任务。让重要的任务优先执行。

#### hash （哈希）
> <font style="color:rgb(51, 51, 51);">Redis hash数据结构 是一个键值对（key-value）集合,它是一个 string 类型的 field 和 value 的映射表，redis本身就是一个key-value型数据库，因此hash数据结构相当于在value中又套了一层key-value型数据。</font>
>
> <font style="color:rgb(51, 51, 51);">所以，redis中hash特别适合存储关系型对象。</font>
>

```shell
127.0.0.1:6379> hmset song name "lige" auth "axing" time "3.02" lang "chinese" likes 20
OK
127.0.0.1:6379> hget song name
"lige"
127.0.0.1:6379> hget song likes
"20"
127.0.0.1:6379> hgetall song
 1) "name"
 2) "lige"
 3) "auth"
 4) "axing"
 5) "time"
 6) "3.02"
 7) "lang"
 8) "chinese"
 9) "likes"
10) "20"
127.0.0.1:6379> 
```

> 更多命令：<!-- 这是一个链接，标题为：https://www.runoob.com/redis/redis-hashes.html -->
[https://www.runoob.com/redis/redis-hashes.html](https://www.runoob.com/redis/redis-hashes.html)
>

##### 应用场景
1. <font style="color:rgb(62, 62, 62);">由于hash数据类型的key-value的特性，用来存储关系型数据库中表记录，是redis中哈希类型最常用的场景。一条记录作为一个key-value，把每列属性值对应成field-value存储在哈希表当中，然后通过key值来区分表当中的主键。</font>
2. <font style="color:rgb(62, 62, 62);">经常被用来存储用户相关信息。优化用户信息的获取，不需要重复从数据库当中读取，提高系统性能。</font>





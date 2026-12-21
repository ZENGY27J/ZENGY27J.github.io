---
title: "Redis底层数据结构"
date: 2020-03-19
draft: false
# description: ""
categories: ["文章"]
tags: ["Redis"]
description: "技术文章与实践记录。"
---
### 1. redis存储结构
redis内部整体的存储结构是一个很大的hashmap，内部是数组实现的hash，key冲突通过挂链表去实现。每个dictEntry为一个key/value对象，value为定义的redisObject。



dictEntry是存储key-value的地方。dictEntry结构体如下：

```c

/*
 * 字典
 */
typedef struct dictEntry {
    // 键
    void *key;
    // 值
    union {
        // 指向具体redisObject
        void *val;
        // 
        uint64_t u64;
        int64_t s64;
    } v;
    // 指向下个哈希表节点，形成链表
    struct dictEntry *next;
} dictEntry;
```

redisObject的结构：

```c
/*
 * Redis 对象
 */
typedef struct redisObject {
    // 类型 4bits
    unsigned type:4;
    // 编码方式 4bits
    unsigned encoding:4;
    // LRU 时间（相对于 server.lruclock） 24bits
    unsigned lru:22;
    // 引用计数 Redis里面的数据可以通过引用计数进行共享 32bits
    int refcount;
    // 指向对象的值 64-bit
    void *ptr;
} robj;
```

*ptr指向具体的数据结构的地址；type表示该对象的类型，即String，list，hash，Set，Zset中的一种，但是为了提高存储效率与程序执行效率，每个对象的底层数据结构实现都不止一种，<font style="color:rgb(62, 62, 62);">encoding 表示对象底层所使用的编码。</font>

<font style="color:rgb(62, 62, 62);">redis对象底层的八种数据结构</font>

```c

 REDIS_ENCODING_INT（long 类型的整数）						int
 REDIS_ENCODING_EMBSTR embstr （编码的简单动态字符串）		embstr
 REDIS_ENCODING_RAW （简单动态字符串）					   raw
 REDIS_ENCODING_HT （字典）								   ht
 REDIS_ENCODING_LINKEDLIST （双端链表）					 linkedlist
 REDIS_ENCODING_ZIPLIST （压缩列表）						 ziplist
 REDIS_ENCODING_INTSET （整数集合）						 intset
 REDIS_ENCODING_SKIPLIST （跳跃表和字典）				    skiplist
```

<!-- 这是一张图片，ocr 内容为：EMBSTR STRING ZIOLIS+ LIST QUICKLIS+ ZIOLIS+ REDIS级批结构 HASH HASHTABLE HASHTABLE SET ZIOLIS+ ZSET SKIPLIS+ -->
![](https://cdn.nlark.com/yuque/0/2022/png/22914514/1648619427333-fabe01e5-032c-49e8-b516-81bde43d5ed3.png)







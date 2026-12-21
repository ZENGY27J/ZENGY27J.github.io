---
title: "java基础"
date: 2018-05-02
draft: false
description: "打牢基础。"
author: "知阳"
categories: ["java"]
tags: ["java", "编程"]
# series: ["系列名称"]
ShowToc: true
TocOpen: true
cover:
  image: "cover.jpg"
  alt: "文章封面描述"
  caption: "可选的封面说明"
  relative: true
---

### 数据类型
#### 基本类型
+ byte-1个字节
+ char--2个字节
+ short--2个字节
+ int--4字节
+ float--4个字节
+ long--8字节
+ double--8字节
+ boolean  true&false

基本类型都有对于的包装类型

基本类型与包装类型相互转换过程叫做自动装箱、自动拆箱

```java
Integer i = 10; //装箱，Integer.valueOf(2)
int j = i;		//拆箱，i.intValue()
```

#### 缓存池
new Integer(123)和Integer.valueOf(123)的区别

+ new Integer(123)每次都会新建一个对象
+ Integer.valueOf(123)会使用缓存持中的对象，多次调用会取得同一个对象的引用

```java
Integer x = new Integer(123);
Integer y = new Integer(123);
x==y;//false
Integer z = Integer.valueOf(123);
Integer k = Integer.valueOf(123);
z==k;//true
```

valueOf()会先判断Integer缓存池中是否存在，存在的话直接返回缓存池中的内容，java8中，缓存池大小-128~127

自动装箱会调用valueOf()方法,所以引用相同的对象

```java
Integer m = 123;
Integer n = 123;
m==n;//true
Integer a = 128;
Integer b = 128;
System.out.println(a == b);//false
```

### String
String不是基本类型，而是引用类型，String被声明为final，不可被继承，(Integer等包装类也不能被继承)

java8中，String内部使用char[]

```java
public final class String
    implements java.io.Serializable, Comparable<String>, CharSequence {
    /** The value is used for character storage. */
    private final char value[];
}
```

java9中，使用byte[]，同时使用coder来标识使用那种哪种编码

```java
public final class String
    implements java.io.Serializable, Comparable<String>, CharSequence {
    /** The value is used for character storage. */
    private final byte[] value;

    /** The identifier of the encoding used to encode the bytes in {@code value}. */
    private final byte coder;
}
```

value数组被final修饰，说明value数组被初始化之后就不能再引用其他数组了，并且String类内部没有改变value数组的方法因此保证了String不可变

> 不可变的好处
>
> + 可以缓存hash值，String的hash值经常被使用，比如用string做hashmap的key。不可变的值使得hash值也不可变，因此只需要进行一次计算
> + String Pool的需要；如果String对象已经被创建过了，那么就会从String Pool中取的引用<!-- 这是一张图片，ocr 内容为：VIM操作 CYC HEAP STRING1 "ABC" STRING2 STRING OBJECT STRING REFERENCE CYC2018 -->
![](images/vim.png)。只有String不可变，才可能使用String常量池
> + 安全性：String作为参数，保证参数不可变
> + 线程安全：在多线程中安全使用
>

#### String,StringBuilder,StringBuffer
##### 可变性
+ String：不可变
+ StringBuilder：可变，线程不安全
+ StringBuffer：可变，线程安全，内部使用synchornized进行同步

##### String Pool 常量池
字符串常量池保存着所有字符串字面量(literal strings)，这些字面量在编译时期就确定了，不仅如此，还可以使用String的intern()方法在运行过程中将字符串添加到常量池中，

当一个字符串调用intern()方法时，如果常量池中已经存在一个字符串和该字符串的值相等（使用equal()方法比较）,那么就会返回常量池中字符串的引用，否则就会在常量池中添加一个新的字符串，然后返回这个新字符串的引用。

```java
String s1 = new String("123");
String s2 = new String("123");
System.out.println(s1 == s2);   //false
System.out.println(s1 == "123");//false
String s3 = s1.intern();
String s4 = s2.intern();
System.out.println(s3 == s4);   //true
System.out.println(s3 == "123");//true
```

可以看到使用new String()的方式是创建了两个新对象S1，S2，是两个不同的字符串，使用intern()方法返回的是同一个字符串的引用，所以S3==S4为true。

> 注意：java7之前，StringPool被放在运行时常量池中，他属于永久代，在java7之后，StringPool被放在了堆中。因为永久代的空间有限，大量使用字符串的场景下会导致OutOfMemoryError。
>

##### new String("abc")
只用这种方式会创建两个对象（如果常量池中没有"abc"这个字符串对象）

+ "abc"属于字符串字面量，因此编译时期会在String Pool中创建一个字符串对象，指向这个"abc"字符串字面量。
+ 而使用new的方式会在堆中创建一个字符串对象，这个对象指向"abc"，上面的S1就是指向这个对象的，S2也是指向一个新new的对象，所以s1==s2为false，因为s1和s2都没直接指向"abc"，换句话说，s1和s2存储的值不是"abc"的地址

```java
public class Test {
    public static void main(String[] args) {
        String s1 = new String("123");
        String s2 = new String("123");
        System.out.println("s1=="+Integer.toHexString(System.identityHashCode(s1)));
        System.out.println("s2=="+Integer.toHexString(System.identityHashCode(s2)));
        System.out.println("123=="+Integer.toHexString(System.identityHashCode("123")));
        String s3 = s1.intern();
        String s4 = s2.intern();
        System.out.println("s3=="+Integer.toHexString(System.identityHashCode(s3)));
        System.out.println("s4=="+Integer.toHexString(System.identityHashCode(s4)));
    }
}
//输出
s1==1c2c22f3
s2==18e8568
123==33e5ccce
s3==33e5ccce
s4==33e5ccce
```

### 运算
java的参数是以值传递的形式传入方法中，而不是引用传递。

如果传递的是对象，对象名存储的是对象的地址，

```java
class PassByValueExample {
    public static void main(String[] args) {
        Dog dog = new Dog("A");
        func(dog);
        System.out.println(dog.getName());          // B
    }

    private static void func(Dog dog) {
        dog.setName("B");
    }
}
```

在方法中改变对象的字段值会改变原对象该字段值，因为引用的是同一个对象。

```java
public class PassByValueExample {
    public static void main(String[] args) {
        Dog dog = new Dog("A");
        System.out.println(dog.getObjectAddress()); // Dog@4554617c
        func(dog);
        System.out.println(dog.getObjectAddress()); // Dog@4554617c
        System.out.println(dog.getName());          // A
    }

    private static void func(Dog dog) {
        System.out.println(dog.getObjectAddress()); // Dog@4554617c
        dog = new Dog("B");
        System.out.println(dog.getObjectAddress()); // Dog@74a14482
        System.out.println(dog.getName());          // B
    }
}
```

但是在方法中将指针引用了其他对象，那么此时方法外和方法内的两个指针指向了不同的对象，在方法中对其所指的对象进行字段修改，对外面指针指向的对象没有影响。



#### float和double
#### 隐式类型转换
#### switch
java7 开始可以使用string对象

不支持long，float，double

### 关键字
#### final
#### static
### Object通用方法
#### equals()
+ 对于基本类型，==判断两个值是否相等，基本类型没有equals()方法
+ 对于引用类型，==判断两个变量是否引用同一个对象，而equals()判断引用的对象是否等价。

#### hashcode()
两个对象等价，hashcode一定相等，反之不然，覆盖equals()方法时一定要覆盖hashcode方法，保证等价的两个对象hashcode也相等

### 继承
#### 访问权限
#### 抽象类和接口
都是用abstract关键字声明，抽象类不能被实例化，只能被继承

java8之后，接口也可以用于默认的方法实现

#### super
#### 重写和重载
### 反射
优点：

+ 可扩展性



缺点：

+ 性能开销
+ 安全限制
+ 内部暴露

### 异常
throwable

error   exception

### 泛型
```java
public class Box<T> {
    // T stands for "Type"
    private T t;
    public void set(T t) { this.t = t; }
    public T get() { return t; }
}
```

### 注解
### 特性
java8：

+ lambda表达式：把函数作为一个方法的参数
+ stream API：函数式编程风格
+ 方法引用
+ 默认方法：接口中有可以实现的方法
+ Date Time API：加强对日期和时间的处理
+ Optional：解决空指针异常


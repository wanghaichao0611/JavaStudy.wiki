# Java的知识点总结(不包括部分并发和socket)
## 第一章 Java语言开发环境
### 1.JDK是由Java API，所谓API（Application Programming Interface）就是Java提供的标准库供编程人员使用，开发人员需要使用这些类来实现Java语言的功能
### 2.一次编译，终生运行的理解:javac.exe将源代码文件转换成字节码文件，JVM的JIT转译成本地机器语言，找到符合自己机器适合的指令.
### 3.Path的环境变量的作用是设置操作系统组寻找执行文件的路径的顺序；ClassPath环境变量的作用是JVM执行Java程序时搜索类的路径顺序.
## 第二章-第五章的总结
### 1.Java语言定义了4类8中基本类型，整形（byte，short,int,long),浮点型(float，double)，布尔型(boolean)，字符型(char).
### 2.Java语言的变量名称可以由英文字母，数字或者下划线组成，此外，Java语言的变量名是区别大小写的
### 3.强制类型转换分为自动类型转换和强制类型转换，从byte->double数据范围类型逐渐变大,布尔型不能转换成其他的类型.
### 4.三种基本的流程结构:顺序结构，分支结构(选择结构)，和循环结构.
### 5.Java语言不支持无条件跳转的goto语句，但是Java提供了三种无条件转移语句，renturn，break，continue，break终止循环体和switch使用，continue必须在循环体中，终止这一转的循环,coutinue在for语句中则会线跳到表达式2，计算并修改变量后再判断循环条件,return返回值.


# Welcome to the XDroid-Base wiki!

`XDroid-Base`包含了`XDroid`的基本功能，可作为一个简单的开发框架，包含开发中常用的一些快速开发类。

# 特性

**XDroid-Databinding**主要有这些特性：

* 提供`SimpleRecAdapter`、`SimpleListAdapte`、`XRecyclerAdapter`、`XListAdapter`等基类，可快速进行开发
* 实现了Memory、Disk、SharedPreferences三种方式的缓存，可自由扩展
* 内置`Glide`，可自由切换其他图片加载库
* 可输出漂亮的`Log`，支持Json、Xml、Throwable等，蝇量级实现
* 内置链式路由
* 内置`Toast`工具类
* 内置常用工具类：`package`、`random`、`file`...,提供的都是非常常用的方法
* 内置加密工具类 `XCodec`，你想要的加密姿势都有
* 引入三方库极少

# Get Started

### 方式一使用，仅需四步：

#### step1  

clone 'XDroid-Base'库到本地:
```groovy
git clone https://github.com/fodroid/XDroid-Base.git
```

#### step2

将`xdroidbase`作为依赖库，在您的app module 中 添加如下依赖:
```groovy
compile project(':xdroidbase')
```

#### step3

拷贝`conf.gradle`到您的项目根目录，并修改项目gradle文件下引入：
```groovy
apply from: "conf.gradle"
```

并添加:

```groovy
allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```

#### step4

调用`XDroidBaseConf`配置类，主要针对log、cache、router、imageloader。若采用默认配置，此步骤可略过.

### 第二种方式，通过JitPack引入

#### step1 在根目录的gradle文件中配置:
```groovy
allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```

#### step2 添加依赖:
```groovy
dependencies {
	        compile 'com.github.fodroid:XDroid-Base:v1.3'
}
```
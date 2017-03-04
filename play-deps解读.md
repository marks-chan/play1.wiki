### play依赖解析机制解读

1. `deps.py`
`play deps`命令的入口，通过这个命令，调用 `play.deps.DependenciesManager`

2. `DependenciesManager`

#### 第一段，dm的代码入口
1. 读取path
2. new一个dm对象做依赖解析，调用的是`deps.resolve`

* 读取`conf/dependencies.yml`文件，使用`YamlParser`进行解析
* 进行ivy配置
 
    解析framework和conf的dependencies.yml文件，格式错误则报错
    设置默认私服为mavenCentral
    设置冲突解决策略，默认使用`PlayConflictManager`定义，然后使用`new LatestConflictManager(new LatestRevisionStrategy())`
    默认ivy配置："~/.ivy2/ivysettings.xml"
    
 
* 读取`clearcache`配置，进行ivy cache删除，直接删除ivy cache目录
* `ResolveEngine`解析yml文件，生成解析报告`ResolveReport`
   确定resolve option：   filter为`"jar", "bundle", "source"`，进行解析

3. 解析结果打印，调用`deps.report`,输出说明`dynamics`和`evicteds`这两种依赖情况
4. 调用`deps.retrieve(report)`，解析、下载和安装依赖

    * 解析
    * 下载
    * 打印输出，说明没有下载到的依赖
    * 安装
    play modules    ： 生成modules/模块名称 对应的目录，清空里面的文件，将module代码（解压）拷贝过去（使用trim配置，还可以把tmp、documentation、test、sample、src这5个目录删除）
    jar：source类型，copy到tmp/lib-src；jar，copy到lib目录

    




5. lib和modules目录的依赖同步

如果配置了sync参数，则自动删除lib和modules目录不同步的jar；否则只是打印输出不同步jar路径
6. 解析安装完，打印输出没有找到的依赖

`ResolveReport`，apache的ivy依赖解析工具
```java

public static void main(String[] args) throws Exception {
        // Paths
        File application = new File(System.getProperty("application.path"));
        File framework = new File(System.getProperty("framework.path"));
        File userHome  = new File(System.getProperty("user.home"));

        DependenciesManager deps = new DependenciesManager(application, framework, userHome);

        ResolveReport report = deps.resolve();
            if(report != null) {
            deps.report();
            List<File> installed = deps.retrieve(report);
            deps.sync(installed);
        }

        if (deps.problems()) {
            System.out.println("~");
            System.out.println("~ Some dependencies are still missing.");
            System.out.println("~");
        } else {
            System.out.println("~");
            System.out.println("~ Done!");
            System.out.println("~");
        }
    }
```
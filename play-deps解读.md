### play依赖解析机制解读

1. `deps.py`
`play deps`命令的入口，通过这个命令，调用 `play.deps.DependenciesManager`

2. `DependenciesManager`

#### 第一段，dm的代码入口
1. 读取path
2. new一个dm对象做依赖解析
3. 解析结果打印，调用`deps.report`,输出说明`dynamics`和`evicteds`这两种依赖情况
4. 调用`deps.retrieve(report)`，解析、下载和安装依赖
5. lib和modules目录的依赖同步
如果配置了sync参数，则自动删除lib和modules目录不同步的jar；否则只是打印输出不同步jar路径
6. 解析安装完，打印输出剩余丢失的依赖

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
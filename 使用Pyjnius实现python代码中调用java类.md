# 使用Pyjnius实现python代码中调用java类
### jpype试验结果
在win上尝试过jpype库，但该库于11年后没有更新，试验结果最终能在win上安装，但是运行调用时python进程直接崩溃退出，故最终不予采用。  
在踩坑过程中发现python的一些问题这里一并记录：
- **编译过程中可能出现error: Unable to find vcvarsall.bat错误**  
jpype本身没有被pip索引于是只能下源码编译安装，初次安装报以上错误。网上多数建议是安装MinGW来提供linux环境从而使用gcc for win的编译器来编译，但这种编译容易因为不如win原生定做的VC导致更多问题（如安装程序里可能检查到平台是win从而在编译命令中使用了VC特有的编译命令）。而本质上，上述错误的原因主要因为python安装脚本在win下会调VC的编译器来编译，而python的安装路径\Lib\distutils下msvc9compiler.py写死了使用VC2008的编译器（对应VS90COMNTOOLS）来编译，若未安装或安装了更高版本，需要自己更改环境变量或者是在安装时设置临时shell的变量，如在命令行里执行  
SET VS90COMNTOOLS=%VS120COMNTOOLS% （VS2013版本）  
SET VS90COMNTOOLS=%VS110COMNTOOLS% （VS2012版本）  
或是设置环境变量VS90COMNTOOLS的值为已经安装的VC编译器版本环境变量（如%VS110COMNTOOLS%）。  
完成这一设置后可以编译。具体参考：http://www.360doc.com/content/15/0414/23/12067640_463261796.shtml

### Pyjnius试验结果
- Pyjnius被pip索引因此在win上可以直接安装。（尝试过下载源码，但在win上编译失败，依赖关系较复杂故没有继续）。使用Pyjnius的一个注意点是根据其源码中对jvm的使用，发现依赖于环境变量的设置。特别地，设置path和java_home的时候需要要细致到E:\java\jdk\jre\bin\server;的程度，也即需要\bin\server而不能只是\bin，否则会在调jvm时引发找不到dll的异常。  
- 其使用例子简单如下：  
```python
from jnius import autoclass  
stack = autoclass('java.util.Stack')  
stack = Stack()  
stack.push('hello')  
stack.push('world')  
stack.pop()  
stack.pop()  
System = autoclass('java.lang.System')  
System.out.println('Hello World')
```
- 调用jar  
要求导出jar后，需要先在python中设置好os.environ['CLASSPATH']词典，此外，要求放置jar的路径不含中文：
```python
import os
os.environ['CLASSPATH'] = "path/to/your.jar"

from jnius import autoclass
Bla = autoclass('pacakagename.targetClass')
```
更多文档可以参考：http://pyjnius.readthedocs.org/en/latest/api.html  
最终试验结果使用Pyjnius可以正常调用自己编写的helloworld类(包括导出jar包实验)。

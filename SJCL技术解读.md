# 概述
SJCL全称为Stanford Javascript Crypto Library(斯坦福Javascript加密库)，来自斯坦福大学信息安全实验室(Stanford Security Lab)，保证了其较高的数学基础和技术水平。

SJCL是独立的纯Javascript算法库，可以独立工作，无第三方依赖，可以直接独立工作在浏览器环境和Nodejs服务端环境。但由于某些数据结构特性的确实，SJCL应该不能运行在老版本的IE上。

当前SJCL的最新版本是1.0.4，主干代码更新于2016年。

我们认为SJCL的主要特点是架构设计水平高、设计和架构清晰合理、运行稳定可靠、熟悉其理念后应用和集成比较方便。其压缩后的库文件比较小(42k)，和其他纯JS算法库相比，性能比较好。另一个显著的特点时其对ECC的支持比较好，使用比较方便。

现阶段我们认为SJCL的主要问题是在服务端和原生内置算法库相比性能有明显的瓶颈问题，CPU占用高，其实不时候于高负载的服务端环境。
此外，SJCL的默认加密算法为aes-128-ccm，虽然更先进安全性更好，但CCM算法应用不够广泛，兼容性不太好；SJCL其他的一些方法和数据结构比较独特，在和其他系统集成和交互时的可开发和移植性比较低。

SJCL的主页是(但实际上，这个主页没有任何实际内容)：

https://crypto.stanford.edu/sjcl/

SJCL的项目主页是:

http://bitwiseshiftleft.github.io/sjcl/

SJCL的Github和Wiki（有很多有用的技术内容）是:

http://github.com/bitwiseshiftleft/sjcl/

https://github.com/bitwiseshiftleft/sjcl/wiki

SJCL的技术文档页面是:

http://bitwiseshiftleft.github.io/sjcl/doc/

# 参考基准性能测试

# 加密和解密分析

# ECC支持
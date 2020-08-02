# 概述
SJCL全称为Stanford Javascript Crypto Library(斯坦福Javascript加密库)，来自斯坦福大学信息安全实验室(Stanford Security Lab)，保证了其较高的数学基础和技术水平。

SJCL是独立的纯Javascript算法库，可以独立工作，无第三方依赖，可以直接独立工作在浏览器环境和Nodejs服务端环境。但由于某些数据结构特性的确实，SJCL应该不能运行在老版本的IE上。按照其项目主页上的说法，其致力于为Javascript环境提高一个安全、强大、快速、小巧、易用和跨平台和浏览器的开源算法程序和工具库。

当前SJCL的最新版本是1.0.4，主干代码更新于2016年。

我们认为SJCL的主要特点是架构设计水平高、设计和架构清晰合理、运行稳定可靠、无依赖方便移植、熟悉其理念后应用和集成比较方便。其压缩后的库文件比较小(42k)，和其他纯JS算法库相比，性能比较好。另一个显著的特点时其对ECC的支持比较好，使用比较方便。

作为一个开源算法库，它主要使用工业标准的AES算法(128/192/256)，支持SHA256摘要函数；HMAC认证编码；PBKFS2密码强化；和CCM和OCB认证加密模式。其内置的参数和配置就已经能够提供很好的攻击防护和完整性检验。

SJCL的ECC模块，提供基于ECDSA和ElGamal技术的非对称加密/解密和签名/验证，以及ECDH密钥(基于ElGamal)协商、密钥序列化和恢复等相关功能。但需要注意，官方的SJCL默认库并不包含ECC模块，(和SHA1)，需要编译或者合成特定的版本。

此外SJCL没有提供对RSA的支持，可能是他们认为ECC已经提供了比较完善成熟的非对称加密算法体系。

SJCL还提供了强大的编解码和编码格式转换模块，能够用一致的方式，实现Base46/URL、HEX、UTF-8、Bits直接进行相互转换。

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

为了检查SJCL在Nodejs环境中的运行性能，我们编写了简单的性能测试脚本如下。




可能这个测试并不特别科学和严格，但应该能够反映和说明问题，就是在类似的应用场景中，SJCL对加密解密和处理能力，和Nodejs原生的crypto具有巨大的性能差距，典型值在1000倍以上。所以，我们认为SJCL并不适合运行在服务端这种负载集中，实时性能要求高的应用场景中。而应该尽量考虑crypto这种原生的系统和框架实现。


# 加密和解密分析

# ECC支持
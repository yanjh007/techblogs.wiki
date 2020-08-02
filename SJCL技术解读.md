# 概述
SJCL全称为Stanford Javascript Crypto Library(斯坦福Javascript加密库)，来自斯坦福大学信息安全实验室(Stanford Security Lab)，保证了其较高的数学基础和技术水平。

SJCL是独立的纯Javascript算法库，可以独立工作，无第三方依赖，可以直接独立工作在浏览器环境和Nodejs服务端环境。但由于某些数据结构特性的确实，SJCL应该不能运行在老版本的IE上。按照其项目主页上的说法，其致力于为Javascript环境提高一个安全、强大、快速、小巧、易用和跨平台和浏览器的开源算法程序和工具库。

当前SJCL的最新版本是1.0.4，主干代码更新于2016年。

SJCL基本上是为浏览器的运行环境测试，下面的链接可以测试SJCL对于当前浏览器的兼容程度：

https://bitwiseshiftleft.github.io/sjcl/browserTest/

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

# 环境准备

## 源代码和功能模块定制
下来命令可以复制源代码，并编译为所需要的版本

    $ git clone https://github.com/bitwiseshiftleft/sjcl.git
    $ cd sjcl
    $ ./configure # Requests for extensions go here, e.g. --with-ecc --with-srp
    $ make sjcl.js
   $ make test  # If any of the tests fail, beware.


## 浏览器引用
直接引用生成的sjcl.js文件

   <html>
     <head>
        ...
        <script type="text/javascript" src="./sjcl.js"></script>
    </head>
    ...
    </html>

引用后，可以在浏览器中直接操作sjcl对象。

## Nodejs引用和示例
在Nodejs项目中，也可以将文件直接复制到项目文件夹中，通过require命令引用，同样使用sjcl对象

    var sjcl = require('./sjcl.js')

    var ciphertext = sjcl.encrypt("password", "Hello World!")
    var plaintext = sjcl.decrypt("password", ciphertext)

    console.log(ciphertext)
    console.log(plaintext)

    // 结果
    {"iv":"A0DOQPxWAlJ5LHjoyhGWcw==","v":1,"iter":1000,"ks":128,"ts":64,"mode":"ccm","adata":"","cipher":"aes",
    "salt":"Kk+ws1Xj0Xo=","ct":"NCPpLCHLLO5mBOGpSUpHdXPgKZA="}
    Hello World!

需要注意，sjcl默认的加密方法，加密后的结果是一个JSON对象的UTF-8字符串，包括了实际加密内容(ct)和一些可以公开的加密参数，后面讲进行具体分析。

# 参考基准性能测试

为了检查SJCL在Nodejs环境中的运行性能，我们编写了简单的性能测试脚本如下。

    const crypto = require("crypto");
    const sjcl   = require("./lib/sjcl");
    // crypt and decrpyt use crypte
    const CC = 1000;

    let slist = Array(CC).fill().map(v=>{
        return crypto.randomBytes(8).toString("hex");
    });

    let tstart = Date.now();
    let iv, salt, cipher, encrypted, decipher, decrypted, ckey, tag;

    for (let i = 0; i < CC ; i++) {
        txt1 = slist[i];
        // encrtyped
        ckey = txt1;
        // ckey = sjcl.codec.hex.toBits(txt1+txt1);
        encrypted = sjcl.encrypt(ckey, txt1);

        // decrypted
        decrypted = sjcl.decrypt(ckey, encrypted);
    }

    console.log("SJCL:", Date.now()-tstart);

    tstart = Date.now();

    const 
    ALGO = 'aes-128-ccm',
    COPTION = {
        authTagLength: 8
    };

    for (let i = 0; i < CC ; i++) {
        txt1 = slist[i];

        iv   = crypto.randomBytes(8);
        salt = crypto.randomBytes(16);
        key  = Buffer.from(txt1);

        // encrtyped 
        cipher = crypto.createCipheriv(ALGO, key, iv, COPTION);
        encrypted = cipher.update(txt1, 'utf-8', 'base64'); // `base64` here represents output encoding
        encrypted += cipher.final('base64');
        tag = cipher.getAuthTag();
    
        // decrtypte 
        decipher = crypto.createDecipheriv(ALGO, key, iv, COPTION);
        decipher.setAuthTag(tag);

        // `base64` encoded encrypted text
        decrypted = decipher.update(encrypted, 'base64', 'utf-8')
        decrypted += decipher.final('utf-8');
    }
    console.log("CRYPTO:", Date.now()-tstart);

在一台 I7 9750H CPU的笔记本电脑上，分别计算1000轮的成绩，分别是 34340和33 (ms)。

可能这个测试并不特别科学和严格，但应该能够反映和说明问题，就是在类似的应用场景中，SJCL对加密解密和处理能力，和Nodejs原生的crypto具有巨大的性能差距，典型值在1000倍以上。所以，我们认为SJCL并不适合运行在服务端这种负载集中，实时性能要求高的应用场景中。而应该尽量考虑crypto这种原生的系统和框架实现。


# 加密和解密分析

# ECC支持
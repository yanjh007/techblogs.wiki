# 概述

基本的需求是，基于Nodejs内置加密模块crypto（无需外部引用和扩展），寻找一个匹配的客户端加密框架(基于浏览器JS技术)，可以实现和crypto的加密信息传递和互操作，包括双向的数据加密和解密。并综合考虑其易用性、程序库大小(因为需要在网络上引用和传递)、加解密性能（不是特别重要）和安全性。

经过综合评估，考虑在客户端使用CryptoJS客户端使用，并基本实现了基本的需求。其github地址在

https://github.com/brix/crypto-js

服务端使用的加密库为Nodejs内置的加密模块crypto。其是nodejs内置模块，技术文档在nodejs官网上。

https://nodejs.org/en/docs/

加密使用的算法为AES-256-CBC(CryptoJS不支持CCM模式，可以使用共享密钥对原始信息进行加密摘要，实现信息签名和验证)，模式为CBC、密钥长度256。
使用IV和SALT来提高安全性。SALT为一个16位长度的hex字符串，IV的长度为32，实际上由两个SALT拼接而成；ITER是循环数，在1000~2000中随机生成。CT为实际加密结果，为一个base64格式的字符串。
这些参数都需要和加密结果一起，在加密和解密端直接进行传递。

SJCL也是一个候选对象，但其默认使用的AES-CCM模式和crypto由一定的兼容问题。还未完全实现可互操作。


# 客户端到服务器 

## 客户端操作

测试使用的版本是3.3.0(3的最新版本)，并使用CDN的方式引入。此文件大小约为17K。

    // 引用
    <script src="https://cdn.bootcdn.net/ajax/libs/crypto-js/3.3.0/crypto-js.min.js"></script>


## 服务端处理

    // 服务端直接引用
    const 
    crypto     = require('crypto');
    
    // 共享密码或密钥
    passwd = ".....";

    // 参数和内容提取
    let [dtext,iv2,it2] = encryptedString.split(",");
     
    // 密钥生成, 确认和客户端的密钥一致
    let key2  =  crypto.pbkdf2Sync(passwd, iv2.substr(0,16), parseInt(it2), CLEN, null);
    console.log("Key2:",key2.toString("hex"));
     
    // 解密对象
     const decipher = crypto.createDecipheriv('aes-256-cbc', key2, Buffer.from(iv2,"hex"));
let decrypted = decipher.update(dtext, 'base64', 'utf8');
decrypted += decipher.final('utf8');

console.log("Decryptd:",decrypted);

# 服务器到客户端
此场景为在服务器端在接受客户端请求后，进行业务处理生成响应数据，对数据进行加密（包括参数初始化和数据准备）。加密信息后，通过网络接口，向客户端传输加密后的信息。客户端收到数据后，对数据进行解密，并进行后一步的业务处理或者数据呈现。

我们现在假设服务端和客户端已经具有共享的密码或者密钥。整个加密过程，可以分为以下几个阶段。




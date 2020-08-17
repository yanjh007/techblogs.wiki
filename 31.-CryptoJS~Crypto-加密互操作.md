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
此场景是客户端和服务端协商密钥后，如果需要提交业务数据，在客户端使用密钥对业务数据进行加密，并提交给服务器；服务器接受到提交的加密数据后，按照数据内容和预先配置信息对信息进行解密，解密后进行实际业务处理。

## 客户端操作

运行环境为浏览器，测试使用的版本是3.3.0(3的最新版本)，并使用CDN的方式引入。此文件大小约为17K。

    // 引用
    <script src="https://cdn.bootcdn.net/ajax/libs/crypto-js/3.3.0/crypto-js.min.js"></script>

    // 原始信息
    const message = JSON.stringify({
       id: 1000,
       name: "中国China"
    });

    // 共享密码或密钥
    passwd = ".....";

    // 固定参数和准备
    let CLEN = 32;  // 密钥长度参数
    let ITER = 1000 + Math.random()*1000 | 0; // 密钥计算轮次
    let iv   = CryptoJS.lib.WordArray.random(8); // 随机生成初始化向量一半
    let salt = iv.toString(); // 作为盐，为字符串
    
    // 密钥生成
    let key1 = CryptoJS.PBKDF2(passwd, salt, { keySize: 256/CLEN, iterations: ITER }); 
    console.log("Key1:",key1.toString());
    
    // 数据加密，结果为一个base64字符串
    const encrypted = CryptoJS.AES.encrypt(message, key1, {
      iv: iv.concat(iv), // two iv 
      padding: CryptoJS.pad.Pkcs7,
      mode: CryptoJS.mode.CBC
    });

    // 封装数据传输，格式为密文,盐和轮次
    const encryptedString = [encrypted.toString(), salt, ITER].join(",");

    // send encryptedString ....

## 服务端处理

    // 服务端直接引用
    const 
    crypto     = require('crypto');
    
    // 共享密码或密钥
    passwd = ".....";

    // 接受数据和内容提取
    let [dtext,salt2,it2] = encryptedString.split(",");
     
    // 密钥生成, 确认和客户端的密钥一致
    let key2  =  crypto.pbkdf2Sync(passwd, salt2, parseInt(it2), CLEN, null);
    console.log("Key2:",key2.toString("hex"));
     
    // 解密对象, 在服务端直接为结果字符串utf8
     const decipher = crypto.createDecipheriv('aes-256-cbc', key2, Buffer.from(salt2+salt2,"hex"));
     let decrypted = decipher.update(dtext, 'base64', 'utf8');
     decrypted += decipher.final('utf8');

     console.log("Decryptd:",decrypted);

可能需要注意的信息和情况包括：
* 基本算法是aes-256-cbc， 但需要使用随机iv和salt。
* salt是一个字符串，但iv在两边都是字节数组或者buffer。
* 这里约定IV为两个salt的拼装，简化处理和传输
* 注意结果编码
* 传输结果的约定格式为： 密文,盐,轮次
* 这里使用了密码衍生的方式，而非直接使用密钥

# 服务器到客户端

此场景为在服务器端在接受客户端请求后，进行业务处理生成响应数据，对数据进行加密（包括参数初始化和数据准备）。加密信息后，通过网络接口，向客户端传输加密后的信息。客户端收到数据后，对数据进行解密，并进行后一步的业务处理或者数据呈现。

我们现在假设服务端和客户端已经具有共享的密码或者密钥。整个加密过程，可以分为以下几个阶段。

## 服务端操作

    // 生成服务器盐和密钥
    let salt3 = crypto.randomBytes(8).toString("hex");
    let key3  = crypto.pbkdf2Sync(passwd, salt2, ITER, CLEN, null);
    console.log("Key3:",key3.toString("hex"));

    // 创建加密对象，并进行加密，加密结果为base64字符串
    const cipher = crypto.createCipheriv('aes-256-cbc', key3, Buffer.from(salt3+salt3,"hex"));
    let crypted = cipher.update(message, 'utf8', 'base64');
    crypted += cipher.final('base64');

    // 包装加密结果并传输给客户端
    crypted = [crypted, salt3, ITER].join(",");
    console.log("Server Cryptd:",crypted);


## 客户端处理

    // 接受并分解接收到的内容
    let [dtext3,salt4,it4] = crypted.split(",");
    // 生成密钥
    let key4 = CryptoJS.PBKDF2(passwd, salt4, { keySize: 256/CLEN, iterations: parseInt(it4) }); 
    console.log("Key4:",key4.toString());

    // 使用密钥解密，注意iv的生成方式，使用两个盐
    let decrypted4 = CryptoJS.AES.decrypt(dtext3, key4, {
        iv: CryptoJS.enc.Hex.parse(salt4+salt4),
        padding: CryptoJS.pad.Pkcs7,
        mode: CryptoJS.mode.CBC
    });

    // 重新转码，还原为字符串原文
    decrypted4 =  decrypted4.toString(CryptoJS.enc.Utf8);
    console.log("Decrypted:",decrypted); 


# 总结和分析

所涉及到的重要方法和参数包括：

## CryptoJS方面

* 随机信息发生

CryptoJS.lib.WordArray.random(8);

* 密码衍生生成密钥，注意keySize，将决定加密算法位数

CryptoJS.PBKDF2(passwd, salt, { keySize: 256/CLEN, iterations: ITER }); 

* AES信息加密，参数包括原文(UTF8字符串)、密钥对象、IV对象、填充模式和加密模式，长度由密钥长度觉得
CryptoJS.AES.encrypt(message, key1, {
  iv: iv.concat(iv), // two iv 
  padding: CryptoJS.pad.Pkcs7,
  mode: CryptoJS.mode.CBC
});

* AES信息解密，参数包括密文(base64字符串)、密钥对象、填充模式和加密模式（和加密一致）
CryptoJS.AES.decrypt(dtext3, key4, {
    iv: CryptoJS.enc.Hex.parse(salt4+salt4),
    padding: CryptoJS.pad.Pkcs7,
    mode: CryptoJS.mode.CBC
});

* 由字符串生成字节数组对象
CryptoJS.enc.Hex.parse(salt4+salt4)

* UTF-8明文编码输出，需要指定输出类型
decrypted4.toString(CryptoJS.enc.Utf8);


## crypto方面

* 生成随机信息并进行编码

crypto.randomBytes(8).toString("hex");

* 密码衍生生成密钥,pbkdf2算法

crypto.pbkdf2Sync(passwd, salt2, ITER, CLEN, null);

* 创建加密对象，参数包括算法模式字符串、密钥和iv buffer

crypto.createCipheriv('aes-256-cbc', key3, Buffer.from(salt3+salt3,"hex"));

* 创建加密对象，参数同加密对象

crypto.createDecipheriv('aes-256-cbc', key2, Buffer.from(salt2+salt2,"hex"));

* 加密解密过程，可以控制输入和输出编码格式

let crypted = cipher.update(message, 'utf8', 'base64');
crypted += cipher.final('base64');

## 想法和感悟
虽然都是Javascript语言，但如果要在服务端和客户端选择不同的技术框架，还是需要做很多适配的工作，特别是安全算法方面，本身的算法模式和参数选项比较多，编码和对象格式不已，很容易产生不兼容的问题。
在各个环节中，最重要的不是加密和解密的实现，而是密钥的生成方式，以及IV的注入。
CryptoJS不支持CCM模式，是比较可惜的地方，如果对安全性有更高要求得话，只能用外部的信息签名和验证方式，保证信息的完整和不可篡改性。
SJCL虽然易用，但具体实现细节不太清楚，可能需要深入了解和充分实验，才能够实现和crypto的匹配。




# 概述
经过一段时间的研究，在CryptoJS和crypto应用的基础上，终于解决了客户端应用sjcl和服务端应用nodejs crypto模块进行AES加密/解密互操作的问题。下详细记录之。

## 基本原理
sjcl对于数据加密的支持是一个比较高层级的。它提供的encrypt和decrypt的方法，其实是一个相当高级的封装。其默认形式是

encrypt(password,text,p,rp)

password是加密的密码(非密钥)；utf8编码的字符串，text是需要加密的原文(utf8字符串)；p是加密参数；rp是加密操作后返回的参数；操作结果为一个JSON形式的utf8字符串。
encrypt方法默认使用了aes-128-ccm加密方式，同时提供了足够的默认安全性；包括可以使用默认随机的salt和iv；默认使用标准pdkdf2和随机盐值对密码进行混淆操作生成加密密钥，然后使用密钥和随机iv对明文进行加密，加密的结果包含了所有需要用到的参数包括生成的salt和iv内容。

可能需要注意的问题在于和普通的AES加密不同，CCM模式引入了authTag，sjcl的tag内容体现在将tag内容增加到加密结果的末尾，并在结果中显示tag的位数参数。另外也需要注意salt和iv的长度设置，sjcl似乎没有特别的限制，但在crypto中需要指定iv长度，可能会造成一些兼容性的问题。最终需要摸索和指定一套两方面都可以接收的参数和设置。

## CCM 模式
CCM(Counter with CBC-MAC，CBC-MAC计数器模式)是AES的一种加密模式。CBC-MAC的全称是带有消息认证码(Message Authentication Code, MAC)的CBC(Cipher Block Chaining，密码分组链接)模式;它基于CBC模式增加了消息验证码，在一个算法中综合实现了消息的加密和认证，可以通过检查信息的完整性，提供了更高的信息安全性。

sjcl的默认AES算法就使用CCM。

和普通的AES算法相比，其加密和解密的内容，多出了authTag。


## PBDFK2 密钥生成
sjcl不直接使用密码进行加密，而是默认使用标准密钥衍生算法PBKDF2(Password-Based Key Derivation Fuction Version 2，基于密码的密钥派生函数第二版)来由密码生成加密用的密钥。PBKDF2的基本原理是基于一个摘要算法，对密码原文加入一个随机的盐值，并进行多轮重复计算，获取一个期望长度的密钥。基本形式如下：

DK = PBKDF2(Password, Salt, Count, Len, Hash)

password是密码原文，salt是盐(应该是随机生成), count是计算轮次，Hash是所采用的摘要算法，Len为所需要的密钥长度。

scjl的默认hash算法为sha256，密钥长度由模式参数确定，默认是128(aes-128-ccm)。

crypto也默认支持pbdfk2，这样两者在前后端有了相同算法的兼容基础。但需要注意要兼容sjcl，需要设置摘要算法为sha256。


## 参数选择
推荐使用的加密算法和模式为: aes-128-ccm(AES对称加密算法，128位密钥长度，CCM模式)


# 客户端 - 服务器
客户端使用sjcl加密信息，并将加密信息通过HTTP Request传输到服务端，进行解密，并完成后续业务。客户端和服务端使用相同的密码，通常由前序的密钥交换过程完成。


## 参数和常数
由于都使用JS，可以使用同一套参数和常数设置。

    const 
    PASSWD = "passwd",  // 密码
    KLEN = 128, // 密钥长度
    TLEN = 8, // Tag长度
    ALGO = 'aes-128-ccm', // 算法
    COPTION = { // crypto 算法参数 
        authTagLength: TLEN
    },
    CTEMPLE = { // sjcl信息模板
        v : 1,
        ks: KLEN,
        ts: TLEN*8,
        mode: "ccm",
        adata:"",
        cipher:"aes"
    },
    ITER = 500 + Math.random()*500 | 0 ; // 轮次 500~999


## 客户端
客户端，当然使用sjcl加密。但在进行加密操作前，需要进行一些精心设置和参数选择。基本过程如下：

    // 准备加密数据
    let ptext = JSON.stringify({
        id: 1000,
        name : "china中国"
    });

    // 生成盐，两个盐为iv，格式为word， 8位hex
    let salt = sjcl.random.randomWords(1);

    // 准备加密参数
    let cp = { 
        mode: "ccm",
        iter: ITER,
        ks: KLEN ,
        ts: TLEN * 8,
        salt: salt,
        iv : salt.concat(salt)
    };

    // 加密结果参数
    let crp = {};
    
    //  执行加密
    let cresult = sjcl.encrypt(PASSWD, ptext, cp, crp);

    // 转换结果，其中密文为ct，base64格式
    let oresult = JSON.parse(cresult);
    
    // 密钥和结果
    console.log("Key:", sjcl.codec.hex.fromBits(crp.key));
    console.log("CT",oresult.ct);

    // 封装结果，供信息传输，格式为 密文，盐，轮次
    let sresult = [oresult.ct,oresult.salt,ITER].join(",");

## 服务端

    // 传输内容，分割
    let [ctext, salt2, iter2] = sresult.split(",");
    // 转换盐值
    salt2 = Buffer.from(salt2,"base64");

    // 生成密钥,hash方法为sha256
    let key2  = crypto.pbkdf2Sync(PASSWD, salt2, parseInt(iter2), KLEN/8 , "sha256");
    console.log("Key2:", key2.toString("hex"));

    // 转换密文为hex，分离加密内容和tag
    let etext = Buffer.from(ctext,"base64").toString("hex");
    let etag = etext.slice(-COPTION.authTagLength*2);
    etext = etext.slice(0,-COPTION.authTagLength*2);
    console.log("CrypedSjcl:",etext,etag);

    // 生成iv和解密对象
    let iv2 = Buffer.concat([salt2,salt2]);
    const decipher = crypto.createDecipheriv(ALGO, key2, iv2 , COPTION);
 
    // 设置 auth tag，解密，直接输出原文utf8
    decipher.setAuthTag(Buffer.from(etag,"hex"));
    let decrypted = decipher.update(etext, 'hex', 'utf8');
    decrypted += decipher.final('utf8');

    console.log("Decrypted:",decrypted);

## 要点
* 密钥可以从crp.key中获取
* sjcl的ccm加密tag，直接附加到加密内容之后，长度由TLEN确定，但需要注意编码(可以转换为hex来处理)
* crypto需要手动基于密码和设置生成密钥，可以检查和客户端密码是否相等
* crypto解密时，需要指定创建option和setAuthTag。

# 服务端 - 客户端
当客户端发起请求时，服务端在业务处理完成后，使用crypto对业务数据进行加密，并响应给客户端，客户端收到响应后，在浏览器中使用sjcl进行解密，并开展业务。

## 服务端
服务端准备业务数据，初始化加密程序，并封装加密信息，响应给客户端。

    // 服务端盐和iv
    let salt3  = crypto.randomBytes(4);

    // 基于盐、密码和设置生成密钥
    let key3   = crypto.pbkdf2Sync(PASSWD, salt3, ITER, KLEN/8 , "sha256");
    console.log("Key3:",key3.toString("hex"));

    // 盐和iv
    let iv3 = Buffer.concat([salt3,salt3]);
    // 创建加密对象，基于key和iv
    const cipher = crypto.createCipheriv(ALGO, key3, iv3, COPTION);
    // 加密操作
    let crypted = cipher.update(ptext, 'utf8', 'hex');
    crypted += cipher.final('hex');
    // 获取tag
    let tag3 = cipher.getAuthTag().toString("hex");

    // 拼接tag，转换并生成响应结果，base64格式
    crypted = crypted+tag3;
    crypted = Buffer.from(crypted,"hex").toString("base64");
    let sresult4 = [crypted,salt3.toString("base64"),ITER].join(",");

## 客户端
客户端使用sjcl在浏览器中进行解密操作，输入为服务端加密后的响应信息。
    
    // 接收响应，分离密文，盐和轮次
    let [etext4,salt4,iter4] = sresult4.split(",");

    // 生成iv
    let iv4 = sjcl.codec.base64.toBits(salt4);
    iv4 = iv4.concat(iv4);
    iv4 = sjcl.codec.base64.fromBits(iv4);
    
    // 基于一个加密模板，准备解密数据
    let cobject = {...CTEMPLE,...{
        iter: parseInt(iter4),
        iv: iv4,
        salt: salt4,
        ct: etext4
    }}

    // 解密操作
    let dresult = sjcl.decrypt(PASSWD, JSON.stringify(cobject));
    console.log("SJCL Decryped:",dresult);






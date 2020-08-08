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


# 客户端
客户端，当然使用sjcl加密。但在进行加密操作前，需要进行一些精心设置和参数选择。基本过程如下：




# 服务端
# 概述
基于ECC的密钥协商体系比较复杂，本例讨论了一种基于简单标准化的DHKE机制。
纯标准DH的实现基于离散对数和求模公式的数学原理。可以简单方便的实现。其保证安全的基本原理和RSA类似，即计算两个质数的乘积非常简单，但由结果来分解成原来的两个质数，在质数非常大的时候却是极为困难的。

其数学证明在这里不在详细阐述，仅讨论简单的实现过程和示例如下：

## 实现原理

* 协商的双方分别为Alice和Bob
* 首先约定双方共同使用两个素数，分别为P(素数)和G(生成数Generator，素质，并且为P的原根)，如P=23, G=5
* Alice选择一个不大于P的秘密整数Av=6，基于Av计算一个公开数Ap=G^Av%P=5^6%23=8
* Bob选择一个不大于P的秘密整数Bv=15，并基于Bv计算一个公开数Bp=G^Bv%P=5^15%23=19
* 双方分别将公开数发送给对方，Alice得到Bp，Bob得到Ap
* Alice基于Bp、Av和P计算，Ak=Bp^Av%P=19^6%23=2
* Bob基于Ap、Bv和P计算，Bk=Ap^Bv%P=8^15%23=2
* 即Ak=BK，完成密钥协商
* 整个过程中P、G、Ap和Bp是公开的，Av和Bv是秘密的

## 实现中的工程问题
DH算法操作本身比较简单，实际应用中的主要问题是需要考虑大整数的计算和处理，特别是在浏览环境中；其他还包括各种数据的编码、转换和传输过程中的兼容性。

* Nodejs Crypto模块，提供了内置的DH对象和相关的支持
* 浏览器端，似乎没有好用的DH实现库(使用复杂、文档缺乏)
* 基于安全性的考虑，需要使用很大的整数，可能会超过浏览器默认的支持(2^53)

使用大整数处理，需要考虑的问题包括：
* 大整数和字符串(hex)之间的转换
* 大整数的数学计算加减乘除
* 大整数的求幂、求余

## 解决方案和考虑
* 服务端还是直接使用了Nodejs Crypto模块的DH相关实现
* 浏览器端使用了自己的实现
* 浏览器端，引用了第三方Bigint库来支持大整数的操作
* 默认使用96位的质数作为P，Hex字符串长度为24为，G=2

## 使用场景
* 客户端和服务端AES密钥协商，多客户端(动态密钥)-单服务端(静态密钥)
* 多个服务端密钥协商(使用DH Group)

详细实现和代码如下：

# 客户端实现
由于使用场景比较单纯，客户端实现基于自行编写的DH方法，但由于兼容性和功能性的需求，需要一个外部依赖BigInteger.js。
可以使用CDN来引用。

这里使用了预制的P和G（少一次信息交换），默认的G=2，简化问题，2是任何素数的原根。

    <script src="https://cdn.bootcdn.net/ajax/libs/big-integer/1.6.48/BigInteger.min.js"></script>

    // 预定义Generator和Prime常数
    const 
    SG = "02",
    SP = "dc8c00f2d4b354c6eabd00b3", 
    SP1 = bigInt(SP,16).divide(10);

    // 基于预定义参数，生成对应的bigint对象，所有计算都基于大整数对象的方法进行    
    const base     = bigInt(SG,16); // generator
    const modulo   = bigInt(SP,16); // prime

    // 全局变量声明，私钥、公钥和计算出的共享密钥
    let vk,pk,sk;
   
    // 私钥生成方法，同时计算对应的公钥 
    function genKeys(){
        // 在0.1P和0.9P中随机选择一个数作为私钥
        vk  = bigInt.randBetween(SP1,SP1.multiply(9));
        // 基于私钥生成公钥
        pk  = base.modPow(vk, modulo);
        // 返回密钥的Hex值，如 6dd1d6e0faf1f7dbe282f0a9，92dc8e1307f007d763267003
        return [vk.toString(16),pk.toString(16)];
    }

    // 共享密钥计算，data为外部公钥，hex格式
    function do_dh(data) {
        document.write("Server Key:<br/>" + data + "<br/><br/>");

        // 计算共享密钥
        let spk = bigInt(data,16);
        let sk  = spk.modPow(vk,modulo);
        sk = sk.toString(16);

        // 可能需要补0，如a2a2972ade96a15e793c89a8
        if (sk.length < 24) sk = (Array(24).fill(0).join('')+sk).slice(-24);
        document.write("Shared Key:<br/>" + sk + "<br/><br/>");
    }


涉及的大整数计算（大整数对象）方法包括：

* bigInt(): 从字符串生成大整数对象，一般为hex
* modPow(): 大整数先幂后余
这个方法是DH计算的核心，没错，bigint库直接提供了这个方法
* divide(): 大整数除
* multiply(): 大整数乘
* randBetween(): 大整数范围随机数据
我们使用这个方法在0.1和0.9之间随机选择整数作为私钥
* toString(16): 大整数转换为字符串


# 客户端实现(SJCL)
在实现的过程中，突然发现平时经常使用的SJCL也有bigint的支持，经过研究发现，SJCL的实现更简单，而且不需要额外的bigint库。所以本章节讨论在其支持下的DH实现。
实现的代码和分析如下：

    const 
    MLEN= 96, // length 
    SP  = "dc8c00f2d4b354c6eabd00b3", // 预置质数，同服务端
    MG  = new sjcl.bn("2"),
    MP  = new sjcl.bn(SP), // 创建bn对象，默认输入为hex字符串
    MP1 = new sjcl.bn(SP).halveM().halveM().halveM(), // random range min
    MP7 = MP1.mul(7); // random range max

    // 全局变量KEY
    let VK,PK,SK;

    // 补位方法
    function pad(skey,klen = 24) {
        if (skey.startsWith("0x")) skey = skey.slice(2);
        return (skey.length < klen) ? (Array(klen).fill(0).join('')+skey).slice(-klen) : skey;
    }

    // 生成密钥对
    function genKeys() {
        while(1) { // 生成随机大整数，检查符合要求
            VK = new sjcl.bn(sjcl.codec.hex.fromBits(sjcl.random.randomWords(MLEN/32)));
            if (VK.greaterEquals(MP1) && MP7.greaterEquals(VK)) break;
        }
        // 计算公钥
        PK = MG.powermod(VK,MP);
        // 返回结果
        return [VK.toString(),PK.toString()];
    }

    // 基于外部公钥data, 计算共享密钥，
    function doDH(data) {
        document.write("Server Key:<br/>" + data + "<br/><br/>");

        let spk = new sjcl.bn(data);
        SK  = spk.powermod(VK,MP).toString();
        SK = pad(SK);

        document.write("Shared Key:<br/>" + SK + "<br/><br/>");
    }

说明和要点如下：
* sjcl.bn是SJCL的大整数对象，提供了常用大整数处理方法
* new sjcl.bn(hex): 创建bn对象,输入为Hex字符串
* b.powermode(): sjcl版本的先幂后余，参数和结果都为bn
* bn.halveM(): bn没有内置整数除法，使用halveM(除2)来代替
* bn.mul(): bn有整数乘法，这里用于确定取随机数的范围为 1/8 ~ 7/8
* bn.greaterEquals(): bn没有提供范围随机数的生成方法，解决方案是随机生成一个给定位数的数值，并检查是否在范围之内
* bn.toString(): 默认输出为0x开头的hex字符串，和其他系统交互时，需要裁剪和补位


## 改进的随机私钥生成
利用bn.random()方法，具体如下

    // 设置最大值对象 MP-2000
    MP1 = MP.sub(new sjcl.bn("2000")); // random max

    // 生成随机数，+1000
    VK = sjcl.bn.random(MP1).add(new sjcl.bn("1000"));
 
# 服务端实现
服务端实现基于crypto的DiffieHellman对象。使用约定参数和预先计算好的服务端密钥对。

    // 常量、预选素数和预设公钥、私钥
    const DH = {
        G : "02", // generator
        P : "dc8c00f2d4b354c6eabd00b3", // prime
        K : "6aa89298740bf8ed53502242", // public key
        V : "6e4822e41c370f8f957fc11e"  // private key
    }

    // 输出方法， param包括客户端提供的公钥，用于计算共享密钥
    exports.dh = (param)=>{
        // 基于预制值创建DH对象
        const alice = crypto.createDiffieHellman(DH.P,"hex",DH.G,"hex");

        // 或者动态生成方式为
        const alice = crypto.createDiffieHellman(96);

        // 生成和设置密钥对
        alice.generateKeys();

        // 使用预制密钥
        alice.setPrivateKey(DH.V,"hex");
        alice.setPublicKey(DH.K,"hex");

        // 计算共享密钥，输出响应
        let skey = alice.computeSecret(param.ck,"hex","hex");
        console.log("Shared Key:", skey);
        return { R:200, C: DH.K }
    }

所涉及的DH对象操作和方法包括：

* createDiffieHellman(): 创建DH对象
参数可以是质数长度，或者预制的P和G(默认为2)

* getPrime(): 获取质数 
如果是根据长度创建的DH对象，测方法获取其自动选择的大质数。

* getGenerator(): 获取生成数
如果不使用预置数据，生成数和质数应该以某种方式，传送给另一方

* generateKeys(): 生成密钥对
自动生成私钥和公钥数据

* setPrivateKey(): 手动设置(预选)私钥，
需要注意，设置私钥，似乎系统不会自动重新计算公钥，即现在没有方法可以从私钥得到对应的公钥

* setPublicKey():  手动设置(预选)公钥
本身意义不大，因为共享密钥计算只使用私钥

* computeSecret()： 计算共享密钥

所有方法都可以指定参数和编码方式，一般为hex。





# 概述

# 客户端实现
由于使用场景比较单纯，客户端实现基于自行编写的DH方法，但由于兼容性和功能性的需求，需要一个外部依赖BigInteger.js。
可以使用CDN来引用。

    <script src="https://cdn.bootcdn.net/ajax/libs/big-integer/1.6.48/BigInteger.min.js"></script>

    // 预定义Generator和Prime常数
    const 
    SG = "02",
    SP = "98063f36c7a526c3", 
    SP1 = bigInt(SP,16).divide(10);

    // 基于预定义参数，生成对应的bigint对象，后面重复使用    
    const base     = bigInt(SG,16); // generator
    const modulo   = bigInt(SP,16); // prime

    // 全局变量声明
    let vk,pk,sk;

   
    // 私钥生成方法，同时计算对应的公钥，generate function base pow / mode, all big int 
    function genKeys(){
        vk  = bigInt.randBetween(SP1,SP1.multiply(9));
        pk  = base.modPow(vk, modulo);
        return [vk.toString(16),pk.toString(16)];
    }

    // 共享密钥计算，data为外部公钥，hex格式
    function do_dh(data) {
        document.write("Server Key:<br/>" + data + "<br/><br/>");

        // 计算共享密钥
        let spk = bigInt(data,16);
        let sk  = spk.modPow(vk,modulo);
        sk = sk.toString(16);

        // 补0
        if (sk.length<16) sk = ("0000000000000000"+sk).slice(-16);
        document.write("Shared Key:<br/>" + sk + "<br/><br/>");
    }


# 服务端实现
服务端实现基于crypto的DiffieHellman对象。

    // 常量、预选素数和预设公钥、私钥
    const DH = {
        G : "02", // generator
        P : "98063f36c7a526c3", // prime
        K : "578eaac72ed5e520", // public key
        V : "432b7da518acea5a"  // private key
    }

    // 输出方法， param包括客户端提供的公钥，用于计算共享密钥
    exports.dh = (param)=>{
        // 创建DH对象
        const alice = crypto.createDiffieHellman(DH.P,"hex",DH.G,"hex");

        // 生成和设置密钥对
        alice.generateKeys();
        alice.setPrivateKey(DH.V,"hex");
        alice.setPublicKey(DH.K,"hex");

        // 计算共享密钥，输出响应
        let skey = alice.computeSecret(param.ck,"hex","hex");
        console.log("Shared Key:", skey);
        return { R:200, C: DH.K }
    }



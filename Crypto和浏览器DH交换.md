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

        let spk = bigInt(data,16);
        let sk  = spk.modPow(vk,modulo);

        document.write("Shared Key:<br/>" + sk.toString(16) + "<br/><br/>");
    }


# 服务端实现
服务端实现基于crypto的DiffieHellman对象。


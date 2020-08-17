# 概述
对于固定查询的使用场景，如分数查询这种方式，其实关系数据库的标准查询，在性能方面并不是一个很好的选择。即使加入想使用redis这种中间缓存架构，也引入了其他的系统和复杂性。需要强调的是，可能当前方案是特别针对查询数据不改变，但对查询性能具有绝对高要求，同时数据量不是大到硬件不能承受的程度而提出的，并不一定适合所有的情况。

本文讨论了另外一种基于数据预加载的查询数据准备和查询处理方式，其基本思路如下：
* 原始数据还是基于关系数据库，如postgres，方便管理和处理
* 查询基于键-值方式，即将查询条件标准化，并转换为一个键
* 引入一种基于内存的键值数据存储架构，最大化查询性能
* 在查询服务启动时，将数据加载入这个内存存储
* 基于内存进行查询处理，基本上无数据库IO

基于以上考虑，本例选择了支持nodejs平台的megaHash npm 包。其项目地址：

https://github.com/jhuckaby/megahash

megaHash虽然是npm包，但看起来并不是纯的Javascript实现，而是C++编码程序的封装，理论上可以提供更底层更好的性能。

# 数据加载

    // 库和存储初始化
    const
    MegaHash = require("megahash"),
    // megaHash实例
    mhash = new MegaHash(),

    // 封装在模型中的initData方法中
    const TB_SCORE = "score_2019";
    exports.initData = async ()=>{
        let qstr = `select hashid, hscore::json score from ${TB_SCORE} `;
    // qparam = [eparam.q];

    let irow = 0;
    let tstart = Date.now();
    const cursor = await pdb.cursor(qstr);
      
    let rows = await cursor.readAsync(100);
    while (rows.length) { // do something with rows
      irow += rows.length;
      rows.map(v=>{
        mhash.set( v.hashid, v.score );
      });
      rows = await cursor.readAsync(100);
    }

    cursor.close();
    console.log(`${irow} Rows Load Done in ${(Date.now() - tstart)} ms`);
    }

为了优化数据加载过程

作为一个性能评估参考，一个典型的数据加载过程，528739条查询对象，可以在6773ms内完成。

# 数据查询
数据加载完成后，查询数据就不是传统的数据库和SQL查询了，而是megaHash数据集操作。直接使用其get方法，非常简单

      // 数据获取 q为查询键
      rr = mhash.get(qparam.q);
      if (rr) {
          f_cb({ R:200, C: { hashid: qparam.q, scores: rr }});
      } else {
          f_cb({ R:204, C: "Not Found" });
      }


作为一个性能评估参考，在测试环境中，在50万条记录中，查询一条典型数据的过程，<4ms。



# 概述
经常会遇到用户提供的是老版本的dbf文件，通常为VirtualFox Pro文件。一般的数据处理方式是，安装VF软件，使用VF打开数据文件，并将文件导入为.csv文件，然后在使用数据库管理工具如navicat连接数据库，并使用其导入功能，将数据导入关系数据库系统（一般为postgres）。

这个过程通常需要人工操作，可能还需要一些特别的配置，另外还需要安装额外的数据管理工具，过程是比较繁琐的。而且不能控制中间的数据处理和转换。
对于相对固定格式的数据输入文件，而且可能需要简单的处理转换的情况下，可以考虑编写简单的数据导入程序来实现数据导入。

经过相关的评估和测试，本文将描述和探讨这一过程的实现。

在nodejs平台上，dfb数据文件的读取，可以使用dbffile的支持。Postgres数据的处理，需要pg库的支持。基本上这两个库就可以实现数据导入过程。整个过程包括数据读取，分析、批量导入等几个阶段，下面详细讨论：


# 读取数据
读取数据的示例代码如下，使用open方法(需要注意设置字符集)，可以获取一个打开的文件对象，和相关的数据属性；最后使用readRecords方法，获取一个数据对象数组。

    // 打开数据文件，注意编码方式
    let dbf = await DBFFile.open(FILE_SCORE ,{ encoding: 'GBK' });
     
    // 查看数据记录数量
    console.log(`DBF file contains ${dbf.recordCount} records.`);

    // 查看字段列表
    console.log(`Field names: ${dbf.fields.map(f => f.name).join(', ')}`);

    // 读取数据
    let records = await dbf.readRecords(dbf.recordCount); //dbf.recordCount


# 写入数据

写入数据的示例代码如下:

    // 计时开始
    let tstart = Date.now();

    // 插入SQL准备，有可能是动态的
    let estr1 = ` insert into score_2020 (hashid,hscore) values `;
    let estr2 = ` on conflict (hashid) DO UPDATE set hscore = excluded.hscore returning *  `;

    // 分批插入 100个
    let k,i,n, ibatch = 200, sparams = [],lparam = [];

    // 常规批次插入语句
    for (n=1; n<ibatch; n+=2) sparams.push(`($${n},$${n+1})`);
    let estr = estr1 + sparams.join(",") + estr2;

    sparams = [];
    for(n=1, i=0, l=records.length; i<l; i++,n+=2) {
        row = records[i]; // 当前记录
        if (n >= ibatch ) { // 中间批执行
            await pdb.query(estr,lparam);
            console.log("R",i+1,row.XM);
            
            n = 1;
            lparam  = [];
        } else if ( i >= (l-1)) { // 最后批执行
            sparams = [];
            // 最后批次语句准备
            for (k=1; k<n; k+=2) sparams.push(`($${k},$${k+1})`);
            estr = estr1 + sparams.join(",") + estr2;
            await pdb.query(estr,lparam);
            console.log("Finish",l,row.XM);
        }
        
        // 数据处理add data 
        hid = crypto.createHash('sha1').update(row.KSH + row.XM).digest("hex");
        hscore = {
            "13": row.YW,
            "14": row.SX,
            "40": row.WY,
            "93": row.ZH,
            "98": row.ZF
        }
        
        // 批次数据
        lparam.push(hid,hscore);
    }

    console.log("Record:",records.length,",Time:", 0|(Date.now()-tstart)/1000);

稍微特殊之处是为了提高数据导入性能，使用了批量处理方式，基本思路是，将数据分割为固定记录数量的批次，一个批次使用一组固定的查询语句，参数为批次中的记录内容。对于最后一批，动态构造执行语句和参数。

经过简单测试，在本场景中，从dbf读取474301条记录，当批次记录数量为100时，处理后输入到pg数据库中用的时间为37s。适当增大批次记录数量，可以提高导入性能，如批次记录数提高到500时，导入时间缩短到24s。但也应该考虑到资源占用和其他性能影响因素，找到比较平衡的设置。


# 说明和注意
在过程中可能需要注意的问题包括

* dbf文件读取的编码，默认为utf-8，对于一般中文的数据文件，可能需要设置为GBK
* 本案使用了批量处理的方式，提高了数据转换导入的性能，同时也提供了一种批量数据插入的处理模式
* dbf数据读取后，为一个对象数组，需要探讨是否支持游标的方式，减少导入过程的资源占用。






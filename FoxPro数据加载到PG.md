
# 概述

# 库和依赖

VF数据文件的读取，需要dffile的支持。
Postgres数据的处理，需要pg库的支持。

# 读取数据

    // 打开数据文件，注意编码方式
    let dbf = await DBFFile.open(FILE_SCORE ,{ encoding: 'GBK' });
     
    // 查看数据记录数量
    console.log(`DBF file contains ${dbf.recordCount} records.`);

    // 查看字段列表
    console.log(`Field names: ${dbf.fields.map(f => f.name).join(', ')}`);

    // 读取数据
    let records = await dbf.readRecords(dbf.recordCount); //dbf.recordCount


# 写入数据



# 说明和注意


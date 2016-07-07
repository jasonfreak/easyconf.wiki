# 1 请求说明
　　根据本指南，我们可以为easyconf开发自己的后端：

| 请求 | 方式 | url | 请求数据 | 返回数据 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 配置管理主页 | GET | \<domain\>/\<main\>.html | 无 | \<main.html\> | domain为域名，main.html为index.html的重命名副本 |
| 初始化 | GET | \<domain\>/\<INIT\> | 无 | \<table.json\> | table.json为表配置文件 |
| 列表查询 | GET | \<domain\>/\<LIST\>?table=\<table\>&data=\<col1,col2...\>&query=\<col1:value1,col2:value2...\>&begin=\<begin\>&count=\<count\> | 无 | 查询返回，见下 | 后端收到请求后，解析data和query参数，data参数和query中的col和value均进行了base64编码。然后组sql语句进行查询，查询出来的结果为数据库中的第begin\*count\+1条到begin\*(count\+1)条。 |
| 删除 | POST | \<domain\>/\<DELETE\> | 删除请求，见下 | 通用返回，见下 | 后端收到请求后，解析query变量。然后组sql语句进行删除。如果原数据不存在，也返回成功。 |
| 更新 | POST | \<domain\>/\<UPDATE\> | 更新请求，见下 |  通用返回，见下 |  后端收到请求后，解析data和query变量。然后组sql语句进行更新。如果原数据不存在，也返回成功。 |
| 新增 | POST | \<domain\>/\<INSERT\> | 新增请求，见下 | 通用返回，见下 |  后端收到请求后，解析data变量。然后组sql语句进行更新。 |
| 候选项查询 | GET | \<domain\>/\<LIST\>?table=\<table\>&key=\<key\>&value=\<value\>&query=\<col1:value1,col2:value2...\> | 无 | 候选项返回，见下 | 后端收到请求后，解析query参数。然后组sql语句进行查询，返回查询结果。 |

　　删除请求：

    `{
        table:<table>,
        query:<col1:value1,col2:value2...>
    }`

　　更新请求：

    `{
        table:<table>,
        data:<col1:value1,col2:value2...>,
        query=<col1:value1,col2:value2...>
    }`

　　新增请求：

    `{
        table:<table>,
        data:<col1:value1,col2:value2...>,
    }`

# 2 返回说明
　　查询返回：

    `{
        result:<00>,                //响应结果，00为成功
        message:<OK>,               //响应信息
        data:[                      //查询无结果则返回空列表
                [                   //查询出来的每一条数据
                    value1,         //每一条数据的每列的值，如果该列是动态下拉框，那么还需要根据表配置文件进行查询组成“key|value”的形式，key和value均base64编码
                    value2,
                    …
                ],
                …
        ]
    }`

    `{
        result:<00>,                 //响应结果，00为成功，插入时01为主键冲突
        message:<OK>,                //响应信息
    }`

　　候选项返回：

    `{
        result:<00>,                //响应结果，00为成功
        message:<OK>,               //响应信息
        data:[                      //如果查询无数据则返回空列表
                {                   //每一条数据
                    key:<key>
                    value:<value>
                }
                …
        ]
    }`


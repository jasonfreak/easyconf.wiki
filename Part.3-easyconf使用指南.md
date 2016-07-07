# 1 基本步骤
　　easyconf的使用可以分为以下几个基本步骤：

![](http://images2015.cnblogs.com/blog/927391/201607/927391-20160707103616483-494962945.jpg)

# 2 表配置文件
　　表配置文件的定制是使用easyconf的核心步骤，让我们看一下这个配置文件中的各种配置项的说明：

    `{
        title:<title>,                      //此处定义了标题显示内容
        table:<table>,                      //表名
        count:10,                           //查询结果每页条数
        columns:                            //此处定义了需要显示的表的各列信息
        [
                {
                    id:<col1>,              //列在数据库中定义的名称
                    name:<列1>,             //列在页面上显示的中文名
                    isShow:<true>,          //在查询结果中是否显示
                    isPrimaryKey:[true],    //是否为主键，在新增页面时，主键的列的控件触发onchange事件后，需要进行唯一性校验。
                    isNull:<true>,          //是否为空，在新增或修改页面时，主键的列的控件触发onchange事件后，需要进行是否为空校验。
                    type:<0>,               //列的数据类型，0- String /1-Long/2-Double/3-Boolean/4-Date
                    control:<0>,            //列在页面上显示的控件类型，0-text/1-combo box
                    check:                  //在新增或修改页面时，主键的列的控件触发onchange事件后所调用的自定义校验函数
                    [
                        {
                        funcname:<function1>,
                        argument:<col1, col2…>
                        },                  //调用函数时，第一个参数为本控件的值，之后的参数为argument中列对应的控件的值。
                        …
                    ],    
                    isSelect:<true>,        //是否作为查询条件。
                    selectType:<0>,         //查询条件，0-精确/1-包含/2-小于/3-大于/4-小于等于/5-大于等于
                    candidate:<0/1>,        //0-固定值，1-动态值，为固定值时从fixed中取候选内容，为动态值时从flexible中取key，value，table和query组sql语句从数据库中查询出候选内容。候选内容的格式为”key-value”。
                    fixed:
                    [
                        {key1:<value1>}, 
                        {key2:<value2>},
                        …
                    ],
                    flexible:
                    {
                        key:<col>,
                        value:<col>,     
                        table:<table>,
                        where:<col1, col2…>
                    },
                    dft:<dft?               //默认值，查询层控件或新增页面对应控件的默认值。
                },
                …
        ]
    }`

# 3 easyconf.js的定制
## 3.1 语言
　　在easyconf.js中我们可以定制前端上显示的要素的名称，提示的信息：

    `//定义控件的显示名称
    names:{
        SEARCH:"查找",
        INSERT:"新增",
        DETAIL:"详情",
        UPDATE:"更新",
        DELETE:"删除",
        FRESH:"刷新",
        PREV:"上页",
        NEXT:"下页",
        GO:"跳转",
        RETURN:"返回",
        COMMIT:"提交",
        OPERATIONS:"操作"
    },
    //定义小标题
    subTitles:['查找', '详情', '更新', '新增'],
    //定义提示信息
    msgs:{
        OK:"通过",
        NOTNULL:"不允许为空",
        INTEGER:"必须为整数",
        DOUBLE:"必须为浮点数",
        TYPEERROR:"类型错误",
        DATE:"必须为日期[YYYY-MM-DD hh:mm:ss.ms]",
        NOTUNIQUE:"数据已存在",
    },`

## 3.2 URL地址
　　在easyconf.js中，我们还可以定义URL地址，譬如域名为“www.domain.com”，定义INSERT请求的URL为“Insert”，那么完整的URL地址为“www.domain.com/Insert”：

    `apps:{
        INIT:"Init",
        LIST:"Search",
        DELETE:"Delete",
        UPDATE:"Update",
        INSERT:"Insert",
        RANGE:"Range"
    },`

## 3.3 自定义校验方法
　　在easyconf.js中，我们还可以自定义校验方法，在服务器配置的例子中，我们定义IP和端口的校验方法如下：

    `// user's function here
    userfunc: {
        checkIp:function(ip) {
            var exp=/^(\d{1,2}|1\d\d|2[0-4]\d|25[0-5])\.(\d{1,2}|1\d\d|2[0-4]\d|25[0-5])\.(\d{1,2}|1\d\d|2[0-4]\d|25[0-5])\.(\d{1,2}|1\d\d|2[0-4]\d|25[0-5])$/; 
            var reg = ip.match(exp);
            if(reg  != null) 
                return true;
            else
                return false;
        },

        checkPort:function(port) {
            if (0 <= port && port <= 65535)
                return true;
            else
                return false;
        }
    }`





*SQL构成：*

    select OP from TABLE.KEY with TIME and INDEX where INDEX_Colu=xxx and time <=123 and time>zxc;
    select 计算值 from 表的KEY with 时间级别 and 索引 where 索引列1=xxx and 索引列n=xxx and 时间 <=123 and 时间>zxc;

支持 limit 语法

查询 维度值 如何处理

查询 多个时间值 如何返回


*样例：*

    select COUNT from tutorial with HOUR and index1 where tutorial_class=xxx and time <=123 and time>zxc;

    select UNION from tutorial with HOUR and index1 where tutorial_class=xxx and time <=123 and time>zxc;

    select UNION_ACTIVE from tutorial with HOUR and index1 where tutorial_class=xxx and time <=123 and time>zxc;

    select SUM from tutorial with MIN and index2 where tutorial_class=xxx and tutorial_adress=xxx and time <=123 and time >zxc;

    select MAX from tutorial with HOUR where tutorial_class=xxx and time <=123 and time >zxc;

    select MIN from tutorial with DAY where tutorial_class=xxx and time <=123 and time >zxc;
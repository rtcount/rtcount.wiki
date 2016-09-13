RTCount XML配置文件样例：

    <all>
	<httpport>9999</httpport>     <!-- RTCount http服务端口，必要 -->
	<kvdb>     <!-- RTCount 访问的ssdb服务配置，必要 -->
		<host>127.0.0.1</host>
		<port>8888</port>
		<minpoolsize>5</minpoolsize>
		<maxpoolsize>1000</maxpoolsize>
	</kvdb>
	<table name="demo">     <!-- RTCount 表结构，name作为表的唯一标识符，不能和其它table名称相同 -->
		<tcpport>9998</tcpport>     <!-- 以TCP方式接收表数据的端口号，所有该端口的数据都作为当前表的日志数据 -->
		<column_terminated>,</column_terminated>    <!-- 表日志列分隔符 -->
		<line_terminated>\n</line_terminated>     <!-- 表日志行分隔符 -->
		<column>key</column>     <!-- 表日志列定义 -->
		<column>timestamp</column>     <!-- 表日志列定义 -->
		<column>key2</column>
		<column>clm1</column>
		<column>clm2</column>
		<column>clm3</column>
		<key name="demo_full">     <!-- key定义，一个表可以有多个key -->
			<key_columnref>key2</key_columnref>     <!-- 指定表的某一列作为计算key值 -->
			<timestamp_columnref>timestamp</timestamp_columnref>     <!-- 指定表的某一列作为时间戳值 -->
			<keyop>     <!-- 指定当前key需要进行哪些计算操作，缺省操作为 UNION -->
                                <op>COUNT</op>     <!-- 计数操作 -->
                                <op>UNION</op>     <!-- 去重操作，包含全局去重和当前时间段去重（对应于游戏的新增和活跃概念） -->
                                <op>SUM</op>     <!-- 累和操作，仅在key_columnref对于的列值是数字的情况下才生效 -->
                                <op>MAX</op>     <!-- 最大值操作，仅在key_columnref对于的列值是数字的情况下才生效 -->
                                <op>MIN</op>     <!-- 最小值操作，仅在key_columnref对于的列值是数字的情况下才生效 -->
			</keyop>
			<timeindex>     <!-- 指定当前key需要哪些时间维度，缺省时间维度为 HOUR,DAY -->
                                <tmindex>MIN</tmindex>
                                <tmindex>MIN5</tmindex>
                                <tmindex>MIN10</tmindex>
                                <tmindex>MIN30</tmindex>
                                <tmindex>HOUR</tmindex>
                                <tmindex>DAY</tmindex>
                                <tmindex>WEEK</tmindex>
                                <tmindex>WEEK2</tmindex>
                                <tmindex>MON</tmindex>
                                <tmindex>YEAR</tmindex>
			</timeindex>
			<index name="index_1">     <!-- 定义一个索引,一个key可以有多个索引 -->
                                <columnref>clm2</columnref>     <!-- 构成索引的表列 -->
                                <columnref>clm1</columnref>     <!-- 构成索引的表列 -->
			</index>
		</key>
	</table>
    </all>





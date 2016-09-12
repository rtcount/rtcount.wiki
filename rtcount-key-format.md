# rtcount ssdb数据结构基础构成：

`[操作域]_ [表名] _ [key名] _ [时间值] _ [索引值1 + … + 索引值n]`


**时间值由以下几种固定格式构成：**

    date_map["ALL"] = "a"

    date_map["MIN"] = "m" + f[0:12]

    date_map["MIN5"] = "5m" + f[0:11] + min5last

    date_map["MIN10"] = "1m" + f[0:11] + "0"

    date_map["MIN30"] = "3m" + f[0:10] + min30last

    date_map["HOUR"] = "h" + f[0:10]

    date_map["DAY"] = "d" + f[0:8]

    date_map["WEEK"] = "w" + fmt.Sprintf("%d%02d", year, week)

    date_map["WEEK2"] = "2w" + fmt.Sprintf("%d%02d", year, week2)

    date_map["MON"] = "mo" + f[0:6]

    date_map["YEAR"] = "y" + f[0:4]


**固定的索引值前缀：**


    /* setting ssdb key pre values */
    const (
    PRE_KEYSET       = "set_"

    PRE_COUNT_KEYOP  = "cot_"

    PRE_NEW_KEYOP    = "new_"

    PRE_ACTIVE_KEYOP = "act_"

    PRE_SUM_KEYOP    = "sum_"

    PRE_MAX_KEYOP    = "max_"

    PRE_MIN_KEYOP    = "min_"

    PRE_INDEX_KEYOP  = "index_"
    )
 
## 以下表"chukong_game"为列：
    <table name="chukong_game">
        <column>c1</column>
  	<column>a1</column>
  	<column>a2</column>

     <key name="dvid">        
            <index name="Channl">
                <columnref>a1</columnref>
                <columnref>c1</columnref>
            </index>
      </key>
    </table>


## 1 COUNT操作：
count操作域为 `cot_`

count的KEY基础构成为：
`"cot_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`


### 1.1 "chukong_game"表Channl key的全时间，全索引的key值为
`cot_chukong_game_dvid_a_a`

               
### 1.2 "chukong_game"表时间为d20160907, 索引a1值为”132”, c1值为”app”的” Channl”key为：
`cot_chukong_game_dvid_d20160907_123app`

## 2 MAX操作：
max操作域为 `max_`

MAX的KEY基础构成为：
`"max_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`


### 2.1 "chukong_game"表Channl key的全时间，全索引的key值为
`max_chukong_game_dvid_a_a`

               
### 2.2 "chukong_game"表时间为d20160907, 索引a1值为”132”, c1值为”app”的” Channl”key为：
`max_ chukong_game_dvid_d20160907_123app`

## 3 MIN操作：
min操作域为 `min_`

MIN的KEY基础构成为：
`"min_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`


### 3.1 "chukong_game"表Channl key的全时间，全索引的key值为
`min_chukong_game_dvid_a_a`

               
### 3.2 "chukong_game"表时间为d20160907, 索引a1值为”132”, c1值为”app”的” Channl”key为：
`min_chukong_game_dvid_d20160907_123app`

## 4 UNION操作：
UNION 有两个值读取，一个是全局新增，一个的当前时间段内的活跃（局部新增）

### 4.1 全局新增

UNION的全局新增操作域为 `new_`
UNION存储全局值的set操作域为 `set_new_`


UNION的KEY全局新增基础构成为：
`"new_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`

全局新增原始值存储在下面的set里面:
`"set_new_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`


### 4.1.1 "chukong_game"表Channl key的全时间，全索引的全局新增key值为：
`new_chukong_game_dvid_a_a`

其全局新增原始值存储在`set_new_chukong_game_dvid_a_a` 里面

               
### 4.1.2 "chukong_game"表时间为d20160907, 索引a1值为”132”, c1值为”app”的” Channl”的全局新增的key值为：
`new_chukong_game_dvid_d20160907_123app`


### 4.2活跃（局部新增）
UNION的活跃操作域为 `act_`
UNION存储活跃的set操作域为 `set_act_`


UNION的KEY基础活跃构成为：
`"act_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`

时间段内的活跃原始值存储在下面的set里面:
`"set_act_" + table.Name + "_" + t_key.Name + "_" + date_val + "_" + indx_val`


### 4.2.1 活跃没有全局活跃

               
### 4.2.2 "chukong_game"表时间为d20160907, 索引a1值为”132”, c1值为”app”的” Channl”的活跃的key值为：
`act_ chukong_game_dvid_d20160907_123app`

其所有key值存储在： `set_act_chukong_game_dvid_d20160907_123app`


## 5 其它：
### 5.1：表索引值存储
为了方便用户查询，我们将每个表的索引原始值存储起来，以方便用户直观的查询和统计。

索引原始值存储结构为：

`[set_index_]_ [表名] _ [索引对应表的列号]`

**"chukong_game"表的索引为：**

因为"chukong_game"中只有c1和a1作为索引了，所以"chukong_game"表有两个索引值：

为a1生成的表索引值为：`set_index_ chukong_game_1`

为c1生成的表索引值为：`set_index_ chukong_game_0`

**为什么要取索引列号，而不用索引名称:**

  索引号是以0起始的编号，它代表当前字段在表日志结构中的数据序列位置，
索引名称经常会被用户改变，如果直接用名称存储，很可能会导致名称失效。
而表的日志结构不会变化，所以这里使用索引对应表的列号来存储
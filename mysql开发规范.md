## MySQL设计规范

### 建表规约

1.【强制】表达是与否概念的字段，必须使用is_xxx的方式命名

（1表示是，0表示否）。

2.【强制】表名、字段名必须使用小写字母或数字，禁止出现数字开头，禁止两个下划线中间只出现数字。数据库字段名的修改代价很大，因为无法进行预发布，所以字段名称需要慎重考虑。

正例：getter\_admin，task\_config，level3\_name

反例：GetterAdmin，taskConfig，level\_3\_name

3.【强制】表名不使用复数名词。

说明：表名应该仅仅表示表里面的实体内容，不应该表示实体数量，对应于 DO类名也是单数形式，符合表达习惯。

4.【强制】禁用保留字，如 desc、range、match、delayed等，请参考 MySQL官方保留字。

5.【强制】主键索引名为 pk\_字段名；唯一索引名为 uk\_字段名；普通索引名则为 idx\_字段名。

说明：pk\_ 即 primary key；uk\_ 即 unique key；idx\_ 即 index的简称。

6.【强制】小数类型为 decimal，禁止使用 float和 double。

说明：float和 double在存储的时候，存在精度损失的问题，很可能在值的比较时，得到不

正确的结果。如果存储的数据范围超过 decimal的范围，建议将数据拆成整数和小数分开存储。

7.【强制】非特殊情况,所有表均有 
 创建时间: create_time (datetime), 创建人: creator_id (int),创建人姓名: creator_name(varchar), 更新时间: update_time(datetime), 更新人: updator_id(int),更新人姓名: updator_name(varchar), 删除状态: delete_flag(int)

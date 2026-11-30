**存储过程**
是一组完成特定功能的 SQL 语句集，经编译后存储在数据库中，用户通过指定存储过程的名字和参数来调用它（oracle-Pl/SQL、SqlServer/T-SQL）；
**存储引擎**
数据在硬盘上怎么存储，数据库底层负责存取数据、索引数据、以及更新、查询数据的核心组件(InnoDb、MyISAM)；
**伸缩性和并行性**
数据库在处理海量数据卷（用户增长、数据量扩大）的能力，以及多处理器环境下同时执行任务的效率；
**HINT**
数据库优化器的提示，用于优化查询性能；
**关系型数据库**
是一种基于关系模型来组织、管理数据的系统，使用行列形式存储数据，并且用结构化 SQL 查询；
**ODBC**
使用一种开放数据库连接的标准接口，它允许不同的应用程序以统一的方式链接并访问数据库；
**JDBC**
它是专门为 Java 语言 设计的数据库连接标准,Java 程序或 JSP 网页可以通过 JDBC 驱动程序与 Oracle、MySQL 等数据库建立连接并交换数据
**OCI**
这是 Oracle 专用的底层网络客户连接接口。它是 Oracle 支持的多种工业标准连接方式之一，通常用于需要高性能、深度集成 Oracle 特性的应用程序
**Windows NT**
是微软公司开发的一系列操作系统（现在 Windows Server 的前身）。SQL Server 最初就是为该系统开发的。而 Oracle 同样支持在该平台上运行，且在 Windows NT 上的操作方式与在 Unix 下基本相同
**UNIX**
这是一种历史悠久、以高可靠性和伸缩性著称的操作系统,Oracle 在 Unix 平台上拥有极其丰富的开发经验和极高的集成度，在处理大数据量的关键业务时，Unix 平台通常被认为比早期的 Windows 平台更具优势
**sql 查询语句顺序问题**
正常查询数据返回使用的是数据在表中的自然顺序，但是如果当前数据执行过修改、编辑、删除等操作，那么这个顺序将会是受到 DBMS 重用回收存储空间的方式影响；
**sql 中子句的定义**
SQL 语句由子句（order By）构成，有些子句是必需的，有些则是可选的。一个子句通常由一个关键字加上所提供的数据组成。子句的例子有我们在前一课看到的 SELECT 语句的 FROM 子句

```sql
select * from table_name order by id;
```

## 0806

**SqlServer 更新语句**

```sql
-- 1、简单多行覆盖
update table_name set colunm_name = value, colunm_name2 = value2 where id= 1;

-- 2、基于关联表（JOIN）更新数据
-- SQL Server 支持在 UPDATE 中使用 FROM 关联其他表进行条件更新。
-- 例如：将销售部 (Sales) 所有员工的提金比例 (Bonus) 增加 10%：
UPDATE e
SET e.Bonus = e.Bonus * 1.10
FROM Employees e
INNER JOIN Departments d ON e.DeptID = d.DeptID
WHERE d.DeptName = 'Sales';

--3、在生产环境使用事务（Transaction）预防误操作：
BEGIN TRANSACTION;

UPDATE Employees
SET Salary = 10000
WHERE EmpID = 101;

-- 确认无误后再提交，如果改错了可以 ROLLBACK 撤销
-- COMMIT;
-- ROLLBACK;
```

## 0821

**常用的文本处理函数**
|函数|说明|
|-----|----|
|返回字符串左边的字符|LEFTO（或使用子字符串函数）|
|返回字符串的长度|LENGTH()(也使用 DATALENGTH()或 LEN())|
|将字符串转换为小写|LOWER()|
|去掉字符串左边的空格|LTRIMO()|
|返回字符串右边的字符|RIGHTO（或使用子字符串函数）|
|去掉字符串右边的空格|RTRIMO|
|提取字符串的组成部分（见表 8-1）|SUBSTR()或 SUBSTRING()|
|返回字符串的 SOUNDEX 值(将任何文本串转换为描述其语音表示的字母数字模式的算法)|SOUNDEX()|
|将字符串转换为大写|UPPER()|

#### SQL 语句学习

> .1 SELECT

```sql
/*
  小知识点1：
  ctrl + k + c 添加注释
  ctrl + k + u 取消注释
*/
SELECT * FROM table_name;
SELECT column1,column2 FROM table_name;
SELECT DISTINCT column1,column2 FROM table_name; // 去重筛选列表项
```

### 1113

#### 1、SqlServe 窗口函数 (ROW_NUMBER())[https://learn.microsoft.com/en-us/sql/t-sql/functions/row-number-transact-sql?view=sql-server-ver16]

- 1.1、语法
<!--
  理解1：PARTITION: 分割、分离；
  理解2：给查询的表数据增加行号；
  理解3：支持分组、排序，增加行号的功能；
-->

```sql
ROW_NUMBER ( )
    OVER ( [ PARTITION BY value_expression , ... [ n ] ] order_by_clause )
```

- 1.2、练习

```sql
-- 筛选表 TEST_TABLE_NAME 中 age !== 0; 的数据，并且按照 Salary 字段降序排列，并且增加行号；
create table TEST_TABLE_NAME(
  id int Null,
  name varchar(50),
  age int null,
  sex varchar(2),
  salary demil(10, 2)
)
insert into TEST_TABLE_NAME values(1, 'zhangsan', 18, '男', 1234.23 );
insert into TEST_TABLE_NAME values(2, 'lisi', 19, '女', 3432.34 );
insert into TEST_TABLE_NAME values(3, 'wangwu', 0, '男', 7893.54 );
insert into TEST_TABLE_NAME values(4, 'zhaoliu', 20, '女', 2387.63 );
insert into TEST_TABLE_NAME values(5, 'liubei', 3, '男', 8297.94 );
insert into TEST_TABLE_NAME values(6, 'guanyu', 58, '女', 1325.76 );
insert into TEST_TABLE_NAME values(7, 'zhangfei', 26, '男', 5657.44 );
insert into TEST_TABLE_NAME values(8, 'xiaojie', 67, '男', 3965.85 );
insert into TEST_TABLE_NAME values(9, 'xiaoli', 10, '女', 7854.36 );
insert into TEST_TABLE_NAME values(10, 'xiaozhang', 23, '男', 5760.45 );

SELECT [name],[age],[salary], ROW_NUMBER() OVER(order by salary DESC)
 From TEST_TABLE_NAME WHERE age <> 0;
```

#### 2、sql 语句练习(demo-数据对接测试库)

```sql
--查询1001实验室暂停合作的所有客户，按照客户ID降序
select * From [DataServicePlatFormDB].[dbo].[pf_dict_companies] where labcode = '1001' and statusflag = 2 order by customerid ASC;
```

# 1120

## 名词解释

**DBO （DateBase Owner）**
是 DB Server 数据库中表、对象、视图的命名空间；
DBO 是 DB Server 数据库中表、对象、视图的命名空间，是数据库中所有对象的默认命名空间；

```sql
-- 数据库名.架构名.表名
select* from [DatePlantFormDB].dbo.pf_dict_companies;
```

**视图 VIEW**
视图是保存在数据库中的一段查询语句，可以像查询表一样使用

```sql
-- 创建视图
CEATE VIEW view_name AS
SELECT * FROM table_name;

-- 视图使用
SELECT * FROM view_name;

-- 删除视图
DROP VIEW view_name;

-- 修改视图
ALTER VIEW view_name AS
SELECT * FROM table_name;

```

- 视图和存储过程的区别
  | 对比 | 视图 View | 存储过程 Stored Procedure |
  |---|---|---|
  | 主要用途 | 封装查询，提供统一的数据结构 | 封装查询或业务操作流程 |
  | 参数 | 普通视图不接收参数 | 可以接收输入、输出参数 |
  | 内部逻辑 | 主要是一条 `SELECT`，可包含 JOIN、聚合等 | 可以有多条 SQL、条件判断、循环、事务等 |
  | 调用方式 | 放在 `SELECT ... FROM` 中 | MySQL 用 `CALL`，SQL Server 用 `EXEC` |
  | 继续组合查询 | 可以继续 `WHERE`、`JOIN`、`GROUP BY` | 通常不能直接放进 `FROM` 或 `JOIN` |
  | 数据修改 | 部分简单视图允许更新底层表 | 可以执行 INSERT、UPDATE、DELETE |
  |优点|视图的价值就在于这种可组合性。多个调用方共享底层查询逻辑，再按自己的需求使用结果|带参数、带执行流程的数据库操作|

```sql
-- View 视图的使用
-- 页面一：查询某个箱子的明细
SELECT *
FROM pis_1002.cargo_box_detail
WHERE cargo_box_id = 123;

-- 页面二：统计每个箱子的进行中记录数
SELECT cargo_box_id, COUNT(*) AS record_count
FROM pis_1002.cargo_box_detail
GROUP BY cargo_box_id;

-- 存储过程的使用
-- 假设箱子 ID 使用 BIGINT 类型
CREATE PROCEDURE pis_1002.GetCargoBoxDetail(IN p_box_id BIGINT)
SELECT *
FROM pis_1002.cargo_box_detail
WHERE cargo_box_id = p_box_id;

CALL pis_1002.GetCargoBoxDetail(123);
```

# 11-23

**SQL 语句(结构化查询语句)**
| 分类 | 全称 | 说明 |
| ---- | ------------------------------ | -------------- |
| DDL | DateBase Difinition Language | 数据库定义语言 |
| DML | DateBase Manipulation Language | 数据库操作语言 |
| DQL | DateBase Query Language | 数据库查询语言 |
| DCL | DateBase Control Language | 数据库控制语言 |

- DDL Definition 数据库定义语言

```SQL
show Databases;
select database(); -- 查询当前使用数据库
create database [if not exists]  db_name [default character utf8mb4];
Drop database [if exists] db_name;
show tables;
show columns from table_name;
show create table table_name;
```

- DML Mainpulation 数据库操作语言

```SQL
-- 插入数据
insert into table_name (column1,column2) values (values1,values2);
insert into table_name (column1,column2) values (values1,values2),(column3,column4) values (values3,values4);
-- 更新数据
update table_name set column1 = values1, column2 = values2 where id = values3;
-- 删除数据
delete from table_name where id = values1;
```

- DQL

```SQL
select name , count(*) as count from table_name where id = 1 group by name having count(*) > 1 order by name asc;
```

- DCL

```SQL
-- 授予 reader 查询 tb_user 的权限
GRANT SELECT ON your_db.tb_user TO 'reader'@'localhost';

-- 查看 reader 拥有的权限
SHOW GRANTS FOR 'reader'@'localhost';

-- 撤销这项查询权限
REVOKE SELECT ON your_db.tb_user FROM 'reader'@'localhost';
```

# 11-24

## 本地部署 mysql 服务，创建测试数据库

```bash
# step1:安装指定mysql版本，在环境变量中添加%MYSQL_HOME%环境变量，并将%MYSQL_HOME%\bin添加到环境变量path中

# step2: 打开终端，管理员身份运行 mysql 提示3306端口连接失败

# step3: 初始化mysql数据库配置
mysqld --initialize-insecure;

# step4: 注册mysql
mysqld -install;

# 启动mysql服务
net start mysql
# 登录mysql
mysql -u root -p
# 创建测试数据库
create database test_db;
# 使用测试数据库
use test_db;
# 创建测试表
create table test_table(
  id int,
  name varchar(100),
  age int
);
# 插入测试数据
insert into test_table values(1, 'zhangsan', 20);
insert into test_table values(2, 'lisi', 21);
insert into test_table values(3, 'wangwu', 22);
# 查询测试数据
select * from test_table;
```

# 11-25

**`ONLY_FULL_GROUP_BY` 是 MySQL 的一种 SQL 校验模式，用来确保分组或聚合查询中的每个输出字段都有明确的取值。**

> 我的理解：普通字段和聚合函数一起使用的时候，必须得指定一个不重复的字段作为分组关键字
> 比如你刚才的 SQL：

```sql
SELECT id, MAX(report_template_id)
FROM config_pathology_library_detail
WHERE deleted_at IS NULL
  AND library_id = 5;
```

假设筛选后有这些数据：

| id  | report_template_id |
| --- | ------------------ |
| 1   | 10                 |
| 2   | 30                 |
| 3   | 20                 |

没有写 `GROUP BY` 时，`MAX()` 会把所有符合条件的记录作为一组，得到 `30`。但这一组有三个 `id`，SQL 没有说明要选哪个，所以这个模式会让查询报错。

**它要求 `SELECT` 中的字段满足以下条件之一**：

- 使用聚合函数计算，例如 `MAX(report_template_id)`、`COUNT(*)`。
- 出现在 `GROUP BY` 中，例如按 `library_id` 分组后输出 `library_id`。
- 能被确定为唯一值，例如由分组主键唯一确定的其他字段，或者被 `WHERE` 条件限定为一个值的字段。

常见的合法写法是：

```sql
SELECT
    library_id,
    MAX(report_template_id) AS max_template_id
FROM config_pathology_library_detail
WHERE deleted_at IS NULL
GROUP BY library_id; -- 这里的过滤字段必须保证是唯一的
```

每个分组都有明确的 `library_id`，而最大模板 ID 由 `MAX()` 计算，因此输出是确定的。

**即使关闭这个模式，原查询中的 `id` 也不保证对应最大模板 ID 的那一行**，数据库可能从组内选择其他行的 `id`。你要找“最大值对应的记录”，仍应使用前面讲的 `ORDER BY ... LIMIT 1`。

## GROUP_CONCAT SEPARATOR

```sql
-- 新知识点
select alias,
       count(*)                                                as total_count,
       GROUP_CONCAT(DISTINCT name ORDER BY name SEPARATOR '、') AS menu_names
from menus
where parent_id IS NOT NULL
group by alias
having count(*) > 1
order by total_count desc;
```

# 11-26

Order By 和 Group By 之间的区别
![alt text](image.png)

# 11-30

**pojo plain old java object 普通的 java 对象**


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

#### 、SQL 语句学习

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

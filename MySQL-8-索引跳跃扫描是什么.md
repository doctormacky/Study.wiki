### 示例背景

假如有下面的employees表
| id | department | position |
| -- | ---------- | -------- |
| 1  | Sales      | Manager  |
| 2  | Sales      | Executive|
| 3  | HR         | Manager  |
| 4  | HR         | Executive|
| 5  | IT         | Manager  |
| 6  | IT         | Executive|

并且，在表上有一个复合索引 (department,position)

#### 查询场景
我们希望查找所有manager 职位的员工
select * from employees where position = 'Manager';

MYSQL8中，先把department 归类，比如归为3类，sales, hr, it
当扫描到sales的时候，如果扫到第一个是manager,并且下一个不是manager的时候，直接会跳出sales部门。
当扫描到HR的时候，如果第一个position不是manager的时候，直接跳出整个HR部门。
上面的这些操作，会大大节省扫描的时间。
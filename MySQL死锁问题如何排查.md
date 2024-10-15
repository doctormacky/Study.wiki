### 问题描述

Mysql中，如果两个事务之间发生了死锁，是比较难发现的。

解决死锁的步骤

1. 保持一致的方案顺序

修改应用程序代码，确保所有事务按照相同的访问顺序来访问表(例如总是先访问products，再访问orders)

2. 减少事务范围
尽可能缩小事务范围，减少持有锁的时间。

3. 使用乐观锁
比如对于某一张表来说，可以使用版本号来实现乐观锁

```sql
update products 
set stock = stock -5 , version = version +1
where id = 1, and version = 0;
```

4. 适当添加索引
比如确保 products.id 有合适的索引

5. 使用行级锁而不是表级锁
InnoDB 默认使用行级锁，但确保不要使用会导致表级锁的操作 (lock tables)
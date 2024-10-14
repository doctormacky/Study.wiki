#### 收集并识别慢SQL
1. 使用数据库提供的慢查询日志功能
2. 应用程序中添加SQL执行时间
3. 使用APM（应用性能管理）工具监控（New Relic, Dynatrace）

**示例： 开启MySQL慢查询日志**

```sql
set global slow_query_log = 'ON';
set global+long_query_time = 2; -- 设置查询阈值为2秒，意味着查询超过2秒的都会被打印 
```

**分析工具**
1. MySQL: 使用 `EXPLAIN` 命令
2. Oracle: 使用 `AUTOTRACE` 或 `DBMS_XPLAN`
3. Postgres 使用 `EXPLAIN ANALYZE`


#### 分析慢sql 语句
抓取SQL： 
1. 从慢查询日志或者应用日志中提取慢SQL 语句
2. 收集执行计划和执行时间



**某电商平台的订单表页面加载缓慢，主要依赖一个慢SQL查询**

### 具体步骤
1. 收集日志： 通过慢查询日志确认问题SQL

```sql
select * from orders where order_date between '2023-01-01' and '2023-12-31';
```

2. 分析执行计划

```sql
EXPLAIN select * from orders where order_date between '2023-01-01' and '2023-12-31';
```
结果显示使用了全表扫描

3. 检查索引： 发现order_date 没有索引，创建索引

```sql
create index idx_order_date on orders(order_date);
```

4. 优化查询结构：
重构为：

```sql
select id, customer_id, order_date from orders where order_date between '2023-01-01' and '2023-12-31';
```

5. 使用Explain 来验证优化

6. 数据库检查 （调整缓存配置以提高读取效率）

7. 性能测试

8. 部署和持续监控



**附优化SQL**

**优化前的sql**
```sql
select orders.id, orders.date, customers.name 
from orders
join customers on orders.customer_id = customer.id
where order.date between '2023-01-01' and '2023-12-31'
order by order.date desc;
```

**优化后的sql**
```sql
select o.id, o.date, c.name
from (select id, date, customer_id from orders 
      where date between '2023-01-01' and '2023-12-31'
) as o
join customers c on o.customer_id = c.id
order by o.date DESC;
```
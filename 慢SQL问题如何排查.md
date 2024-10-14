
优化前的sql
```sql
select orders.id, orders.date, customers.name 
from orders
join customers on orders.customer_id = customer.id
where order.date between '2023-01-01' and '2023-12-31'
order by order.date desc;
```

优化后的sql
```sql
select o.id, o.date, c.name
from (select id, date, customer_id from orders 
      where date between '2023-01-01' and '2023-12-31'
) as o
join customers c on o.customer_id = c.id
order by o.date DESC;
```
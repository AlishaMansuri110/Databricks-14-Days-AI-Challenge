### Tasks:

1. Upload sample e-commerce CSV
2. Read data into DataFrame
3. Perform basic operations: select, filter, groupBy, orderBy
4. Export results

CODE:
   events = spark.read.csv(
    "/Volumes/workspace/ecommerce/ecommerce_data/2019-Oct.csv",
    header=True,
    inferSchema=True
)
# Select columns
events.select("event_type", "brand", "price").show(10)

# Filter expensive products
events.filter(events.price > 100).count()

# Group by event type
events.groupBy("event_type").count().show()

# Top 5 brands by events
top_brands = (
    events.groupBy("brand")
    .count()
    .orderBy("count", ascending=False)
    .limit(5)
)

top_brands.show()

OUTPUT:
+----------+--------+-------+
|event_type|   brand|  price|
+----------+--------+-------+
|      view|shiseido|  35.79|
|      view|    aqua|   33.2|
|      view|    NULL|  543.1|
|      view|  lenovo| 251.74|
|      view|   apple|1081.98|
|      view|  pulser| 908.62|
|      view|   creed| 380.96|
|      view|luminarc|  41.16|
|      view|   baden| 102.71|
|      view|  huawei| 566.01|
+----------+--------+-------+
only showing top 10 rows
+----------+--------+
|event_type|   count|
+----------+--------+
|  purchase|  742849|
|      cart|  926516|
|      view|40779399|
+----------+--------+

+-------+-------+
|  brand|  count|
+-------+-------+
|   NULL|6113008|
|samsung|5282775|
|  apple|4122554|
| xiaomi|3083763|
| huawei|1111205|
+-------+-------+

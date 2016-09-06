# 关于保单重构的设计

标签（空格分隔）： 重构

---

##数据库重构

###1. insurance_policy表结构
|字段名   |属性       | 是否为空    |描述                  |
|:------:|:-----:    |:----:       |:----:                |
|id        |bigint(20)  |否           |主键                  |
|insure_num|bigint(20)|否|投保单号|
|product_id|int(11)|是|运营产品ID|
|plan_id|int(11)|是|运营计划ID|
|base_productId|int(11)|是|基础产品ID|
|base_planId|int(11)|是|基础计划Id|
|vip_price|


| Left Aligned | Centered | Right Aligned | Left Aligned | Centered | Right Aligned |
| :----------- | :------: | ------------: | :----------- | :------: | ------------: |
| Cell 1       | Cell 2   | Cell 3        | Cell 4       | Cell 5   | Cell 6        |
| Cell 7       | Cell 8   | Cell 9        | Cell 10      | Cell 11  | Cell 12       |


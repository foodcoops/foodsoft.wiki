An important feature of [foodsoft](https://github.com/foodcoops/foodsoft) is keeping track of article quantities. This page describes the different kinds of article quantities used throughout foodsoft.

For an extensive example of how articles are distributed in an order cycle, please see [doc/README_FOR_APP](https://github.com/foodcoops/foodsoft/blob/master/doc/README_FOR_APP).

* `Article` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L34), [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/article.rb)
  * `#quantity` - number of articles in stock
* `OrderArticle` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L190), [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/order_article.rb)
  * `#quantity` + `#tolerance` - sum of all related `GroupOrderArticle` quantities and tolerances
  * `#units_to_order` - when the order is open, number of units that will be ordered based on the total quantity and tolerance; else, the number of units that have been ordered (TO UPDATE: number of units to be ordered based on member orders)
  * TO ADD: `#units_ordered` - actual amount ordered (may be different e.g. to fill unit quantity)
  * TO ADD: `#units_billed` - actual amount billed (as appearing on invoice; may be different e.g. because of availability)
  * TO ADD: `#units_received` - actual amount received (may be different e.g. because of misunderstanding)
* `GroupOrderArticle` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L97), [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/group_order_article.rb)
  * `#quantity` + `#tolerance` - total quantity and tolerance requested by member
  * `#result` - total received quantity for member, or `nil` when order is still open
* `GroupOrderArticleQuantity` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L88), [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/group_order_article_quantity.rb)
  * `#quantity` + `#tolerance` - quantity and tolerance ordered at that time (see README_FOR_APP for more details)

The fields marked "TO ADD" are not present at the moment, but may be added for [foodcoop-adam/foodsoft#2](https://github.com/foodcoop-adam/foodsoft/issues/2) and [foodcoop-adam/foodsoft#17](https://github.com/foodcoop-adam/foodsoft/issues/17).
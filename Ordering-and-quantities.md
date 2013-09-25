An important feature of [foodsoft](https://github.com/foodcoops/foodsoft) is keeping track of article quantities. This page describes the different kinds of article quantities used throughout foodsoft.

For an extensive example of how articles are distributed in an order cycle, please see [doc/README_FOR_APP](https://github.com/foodcoops/foodsoft/blob/master/doc/README_FOR_APP).

* `Article` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L34) [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/article.rb)
  * `#quantity` - number of articles in stock
* `OrderArticle` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L190) [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/order_article.rb)
  * `#quantity` + `#tolerance`
  * `#units_to_order`
* `GroupOrderArticle` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L97) [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/group_order_article.rb)
  * `#quantity` + `#tolerance`
  * `#result`
* `GroupOrderArticleQuantity` [db](https://github.com/foodcoops/foodsoft/blob/master/db/schema.rb#L88) [model](https://github.com/foodcoops/foodsoft/blob/master/app/models/group_order_article_quantity.rb)
  * `#quantity` + `#tolerance`

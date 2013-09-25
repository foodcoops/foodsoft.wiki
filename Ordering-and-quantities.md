An important feature of [foodsoft](https://github.com/foodcoops/foodsoft) is keeping track of article quantities. This page describes the different kinds of article quantities used inside foodsoft.

For an extensive example of how articles are distributed in a complete order cycle, please see [doc/README_FOR_APP](https://github.com/foodcoops/foodsoft/blob/master/doc/README_FOR_APP).

* `OrderArticle`
  * `#quantity` + `#tolerance`
  * `#units_to_order`
* `GroupOrderArticle`
  * `#quantity` + `#tolerance`
  * `#result`
* `GroupOrderArticleQuantity`
  * `#quantity` + `#tolerance`
* `Article`
  * `#quantity` - number of articles in stock

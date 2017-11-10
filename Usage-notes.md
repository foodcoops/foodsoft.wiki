Notes for using foodsoft, which may eventually end up in user documentation.

### Hints
* Returning empty bottles (deposit): create a product with a negative deposit. [#208](https://github.com/foodcoops/foodsoft/issues/208)
* To include images in a wiki page, use `[[Image:http://my/image.png]]`
* You can add text to the login page by creating a wiki page called _Public frontpage_.
  * try enclosing it with `<div class="well">Hello</div>`
* You can add text to the dashboard by creating a wiki page called _Dashboard_.
* You can put dynamic text in wiki pages and the footer using a code surrounded by `{{` and `}}`. For example, `{{homepage}}` will expand to your foodcoop's homepage. [See all variables](https://github.com/foodcoops/foodsoft/blob/master/lib/foodsoft/expansion_variables.rb).

### Workarounds for known issues
* Using a foodcoop postcode starting with 0: add a space in front of the number. [#334](https://github.com/foodcoops/foodsoft/issues/334)
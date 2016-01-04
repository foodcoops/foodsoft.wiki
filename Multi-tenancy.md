[Foodsoft](https://github.com/foodcoops/foodsoft) has a multicoops feature, which allows different foodcoops to run on a single Foodsoft installation. This is generally called multi-tenancy. In the foodcoop configuration `config/app_config.yml` the multicoops feature can be enabled with the `multi_coop_install` parameter, giving each foodcoop its own configuration key.


## Different approaches

_This section is for developers._

This is called schema-based multi-tenancy, where each tenant (foodcoop) has its own database. There are [pros and cons](http://railscraft.tumblr.com/post/21403448184/multi-tenanting-ruby-on-rails-applications-on-heroku) for both the schema- and role-based approach.

The [multishared](https://github.com/foodcoop-adam/foodsoft/tree/feature-group_order_ajax-adam/lib/foodsoft_multishared) plugin brings role-based multi-tenancy to foodsoft, adding a `scope` column to several models. This is far from polished, though.

Role-based multi-tenancy prepares the way to
* allow different foodcoops to work together, e.g. sharing orders;
* move users between foodcoops;
* extract statistics over multiple foodcoops (e.g. popular articles, turnover).

### Links
* there are [multiple gems](https://www.ruby-toolbox.com/categories/Multitenancy) providing multitenancy, e.g. [milia](https://github.com/dsaronin/milia), [acts_as_tentant](https://github.com/ErwinM/acts_as_tenant)
* [Multi-tenanting Ruby on Rails Applications on Heroku](http://railscraft.tumblr.com/post/21403448184/multi-tenanting-ruby-on-rails-applications-on-heroku)
* [Railscast on multi-tenancy with scopes](http://railscasts.com/episodes/388-multitenancy-with-scopes) (paid)

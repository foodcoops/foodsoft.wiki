[Foodsoft](https://github.com/foodcoops/foodsoft) has a multicoops feature, which allows different foodcoops to run on a single Foodsoft installation. This is generally called multi-tenancy. In the foodcoop configuration `config/app_config.yml` the multicoops feature can be enabled with the `multi_coop_install` parameter, giving each foodcoop its own configuration key.

To illustrate this, here is an abridged `config/app_config.yml` showing how configuration works:

```yaml
default: &defaults
  multi_coop_install: true   # need to set this to `true` for the multicoops feature
  default_scope: yummycoop   # redirect to this coop when none is specified in the url
  # other settings common to all coops, like the mailer configuration
  protocol: https
  host: app.foodcoops.test

yummycoop:
  # use defaults as a template, then override settings specific for this coop
  <<: *defaults
  name: Yummy Coop
  homepage: http://yummycoop.test/
  help_url: https://yummecoop.test/foodsoft-help/
  # each coop needs to have its own database
  database:
    database: fs_yummycoop
    username: fs_yummycoop
    password: v3rys1cret  

bread-and-butter:
  <<: *defaults
  name: Bread and Butter
  database:
    database: fs_breadbutter
    username: fs_breadbutter
    password: s0meth1ng3lse

# environment setting needed for starting the webserver
production:
  <<: *defaults
```

With this, visiting https://app.foodcoops.test/ will redirect to _Yummy Coop_'s Foodsoft at https://app.foodcoops.test/yummycoop/, while _Bread and Butter_'s Foodsoft is reachable at https://app.foodcoops.test/breand-and-butter/.

#### Rake tasks

To run rake tasks for multiple coops - e.g. `rake db:migrate` after upgrading Foodsoft -, you can use `rake multicoops:run TASK=db:migrate` (or whatever task you want to run). Running a task for a single coop can be done using something like `rake multicoops:run_single FOODCOOP=yummycoop TASK=db:migrate:status`. Please note that you don't need to change your cronjobs (they run for all coops [by default](https://github.com/foodcoops/foodsoft/blob/master/config/schedule.rb)).

#### Shared database

If you're running multiple foodcoops on a single server, Foodsoft's [shared database feature](https://github.com/foodcoops/foodsoft/wiki/Shared-database) may be interesting to you.



## Different approaches

_This section is for developers._

This is called schema-based multi-tenancy, where each tenant (foodcoop) has its own database. There are [pros and cons](http://railscraft.tumblr.com/post/21403448184/multi-tenanting-ruby-on-rails-applications-on-heroku) for both the schema- and role-based approach.

The [multishared](https://github.com/foodcoop-adam/foodsoft/tree/feature-group_order_ajax-adam/lib/foodsoft_multishared) plugin was an experiment to bring role-based multi-tenancy to foodsoft, adding a `scope` column to several models. This is far from polished, but worked. In practice, something like [Open Food Network](https://github.com/openfoodfoundation/openfoodnetwork) may be more suitable here.

Role-based multi-tenancy prepares the way to
* allow different foodcoops to work together, e.g. sharing orders;
* move users between foodcoops;
* extract statistics over multiple foodcoops (e.g. popular articles, turnover).

### Links
* there are [multiple gems](https://www.ruby-toolbox.com/categories/Multitenancy) providing multitenancy, e.g. [milia](https://github.com/dsaronin/milia), [acts_as_tentant](https://github.com/ErwinM/acts_as_tenant)
* [Multi-tenanting Ruby on Rails Applications on Heroku](http://railscraft.tumblr.com/post/21403448184/multi-tenanting-ruby-on-rails-applications-on-heroku)
* [Railscast on multi-tenancy with scopes](http://railscasts.com/episodes/388-multitenancy-with-scopes) (paid)

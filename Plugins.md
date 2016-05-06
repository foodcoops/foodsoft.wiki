Some features are only interesting for a number of foodcoops (like online payments); and some functionality is independent of the rest of foodsoft, but would be nice to have (like a wiki). These are candidates for foodsoft plugins.

## Bundled plugins

* [wiki](https://github.com/foodcoops/foodsoft/tree/master/plugins/wiki) - foodsoft's wiki pages (enabled by default)
* [messages](https://github.com/foodcoops/foodsoft/tree/master/plugins/messages) - foodsoft's messaging system (enabled by default)
* [current_orders](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_current_orders) - new screens working on all "current" orders as if they were one.
* [uservoice](https://github.com/foodcoops/foodsoft/tree/master/plugins/uservoice) - [Uservoice](https://uservoice.com) integration
* [documents](https://github.com/foodcoops/foodsoft/tree/master/plugins/documents) - sharing files and documents

## External plugins

* [mollie](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_mollie) - online payment for Dutch banks using iDEAL
* [adyen](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_adyen) - self-service online payment, as well as  PIN payment using Adyen app and shuttle
* [signup](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_signup) - allow prospective members to signup for an account, which needs to be approved to become a full member
* [userinfo](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_userinfo) - Simple component to use foodsoft authentication in other systems (phpBB provided).
* [mailall](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_mailall) - Adds a button on the user admin page to mail all users or a selection, and download a CSV.


## External scripts

* [FoodCoopOrderer](https://github.com/mgieseking/FoodCoopOrderer) - Import from webshops and export to webshops running an [ecoinform webshop](http://ecoinform.de/Beispiel%20Shops.35.html)


## Plugins in development
* [vokomokum](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_vokomokum) - integration with [Vokomokum](http://www.vokomokum.nl/) accounts and finances
* [payorder](https://github.com/foodcoop-adam/foodsoft/tree/master/lib/foodsoft_payorder) - allow members to pay directly after they've placed their order


## Installing a plugin

* Add the plugin to your `Gemfile`
  ```Gemfile
  gem 'foodsoft_sayhi', path: 'path/to/foodsoft_sayhi'
  ```
* Run `bundle install` to make sure new dependencies are installed
* Import database migrations: `rake railties:install:migrations` ([RoR guide](http://guides.rubyonrails.org/engines.html#engine-setup))
* Run database migrations: `rake db:migrate`
* Review the plugin's README, you may want to add foodcoop configuration options.

### Updating

When you've updated a foodsoft plugin, you need to run the following commands:
* `bundle install`
* `rake railties:install:migrations` (extra step for plugins)
* `rake db:migrate`
* in production, with plugins using [deface](http://rubygems.org/gems/deface), you may want to [precompile templates](https://github.com/spree/deface/blob/master/README.markdown#production--precompiling) for performance

## Creating a new plugin

This is explained in [[Plugin development]].

Some features are only interesting for a number of foodcoops (like online payments); and some functionality is independent of the rest of foodsoft, but would be nice to have (like a wiki). These are candidates for foodsoft plugins.

## Existing plugins

None at this moment.

## Plugins in development

* [mollie](https://github.com/foodcoop-adam/foodsoft/tree/onlinepay/lib/foodsoft_mollie) - online payment for Dutch banks using iDEAL
* [adyen](https://github.com/foodcoop-adam/foodsoft/tree/onlinepay/lib/foodsoft_adyen) - self-service PIN payment using Adyen app and shuttle

## Writing a plugin

_This is a collection of notes that, I hope, will eventually expand to a guide to creating plugins for foodsoft._

In the foodsoft root directory, generate a new plugin. We keep plugins in the "lib" directory, and their names are prefixed with "foodsoft_".
```
rails plugin new lib/foodsoft_myplugin --full --skip-gemfile
```
The `--full` option indicates that we're not only creating a rails [plugin](http://guides.rubyonrails.org/plugins.html), but also an [engine](http://guides.rubyonrails.org/engines.html), which can define new views and controllers.

Now modify the generated files, at least: "foodsoft_myplugin.gemspec" and "README.md".

To enable the plugin for foodsoft, add the following line to foodsoft's "Gemfile":
```Gemfile
gem 'foodsoft_myplugin', path: 'lib/foodsoft_myplugin'
```
When you run the rails server, you should see an unmodified foodsoft, but with the knowledge that the new plugin code is being loaded.


### Adding a configuration option

There are two kinds of configuration options: foodcoop-specific ones (as defined in "config/app_config.yml"), and Rails application configuration (which is defined in "config/application.rb", as well as in the environments). The latter can be specific to the (development/production/test) environment.

To add a foodcoop-specific option, you don't need to do anything special - you can look at `FoodsoftConfig[:my_option]` to access it. Do handle the case when the option isn't present. And please document it in your plugin's "README.md".

To add a Rails configuration option, however, you need to define it first.

Create a file "lib/foodsoft_myplugin/lib/foodsoft_myplugin/configuration.rb" defining the plugin's configuration options:

```ruby
module FoodsoftMyplugin
  class Configuration
    def initialize
      @my_option = 'The Default'
    end
    attr_accessor :my_option
  end
end
```

Then, in "lib/foodsoft_myplugin/lib/foodsoft_myplugin.rb", include it in the engine:

```ruby
require 'foodsoft_myplugin/engine'
require 'foodsoft_myplugin/configuration'
require 'foodsoft_myplugin/railtie'

module FoodsoftMyplugin
  def self.configuration
    @configuration ||= FoodsoftMyplugin::Configuration.new
  end
end
```

Now you can set the option in foodsoft's "config/application.rb", or, for example, in "config/environments/production.rb". Please surround this with a test to see if the plugin is defined - so that the same configuration can be used when the plugin is disabled too:

```ruby
Foodsoft::Application.configure do
  # Myplugin configuration
  if defined? FoodsoftMyplugin
    config.my_option = 'Something Else'
  end
end
```

When you're writing a plugin that is to be included in foodsoft, please add such a section to the bottom of both the development sample and production environment configuration. And in case of a foodcoop-specific option, please add a comment to "config/app_config.yml.SAMPLE" explaining the option and a note that this plugin needs to be enabled to use it.

### Adding to the navigation bar

Foodsoft uses [simple-navigation](https://github.com/andi/simple-navigation) for its navigation bar. It is possible to add items from within plugins. This is a bit of a hack, since there is currently no generally accepted way to do that within simple-navigation (but it's on their wishlist). The current approach is based on [this gist](https://gist.github.com/mjtko/4873ee0c112b6bd646f8).

Foodsoft's navigation is setup in `config/navigation.rb`. This (will) includes a call to the `navigation` method of all engines (plugins) when they exist. This allows a plugin to modify the menu. This is done by adding this method to the plugin's `Engine` class, typically in `lib/foodsoft_plugin/lib/_plugin_name/engine.rb`.

Example of adding a top-level menu item:
```ruby
class Engine << ::Rails::Engine
  def navigation(primary, context)
    primary.item :nice, 'Nice', nice_path
  end
end
```

Example of adding a second-level item (in the existing foodcoop submenu):
```ruby
class Engine << ::Rails::Engine
  def navigation(primary, context)
    primary[:foodcoop].sub_navigation.items <<
      SimpleNavigation::Item.new(primary, :sayhi, I18n.t('sayhi.navigation.sayhi'), context.sayhi_path)
  end
end
```


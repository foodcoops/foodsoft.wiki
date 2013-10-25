Some features are only interesting for a number of foodcoops (like online payments); and some functionality is independent of the rest of foodsoft, but would be nice to have (like a wiki). These are candidates for foodsoft plugins.

At the moment, there are no plugins, but some work is being done.

## Existing plugins

None at this moment.

## Plugins in development

* [mollie](https://github.com/foodcoop-adam/foodsoft/tree/onlinepay/lib/foodsoft_mollie) - online payment for Dutch banks using iDEAL
* [adyen](https://github.com/foodcoop-adam/foodsoft/tree/onlinepay/lib/foodsoft_adyen) - self-service PIN payment using Adyen app and shuttle

## Writing a plugin

This is a collection of notes that, I hope, will eventually expand to a guide to creating plugins for foodsoft.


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


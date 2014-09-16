The main documents for running foodsoft in production are kept in the source tree: [setup production](https://github.com/foodcoops/foodsoft/blob/master/doc/SETUP_PRODUCTION.md) and [deployment](https://github.com/foodcoops/foodsoft/blob/master/doc/DEPLOYMENT.md). But they contain hardly anything useful right now. Please add your notes to this page, and eventually they might end up in a coherent document in the aforementioned links.

Foodcoop-adam's [deployment notes](https://github.com/foodcoop-adam/foodsoft/wiki/Deployment).

Hosting environment
-------------------
* [mod_passenger](http://phusionpassenger.com/) is often used, with [RVM](http://rvm.io/) (foodcoop-adam's [install guide](https://github.com/foodcoop-adam/foodsoft/wiki/Deployment))
* On Dreamhost, [this may be useful](http://blog.micahchalmer.net/blog/2012/dreamhost-shared-hosting-rbenv)

Sending mail
------------
Foodsoft needs to send emails (at the very least, to reset passwords). With all the spam-combat-techniques, it can be challenging to run your own internet-facing mail server, it may be easier to use your internet access/service provider's (or Google, if you use GMail). [Read more here](http://foodsoft.51229.x6.nabble.com/Re-VM-appliance-I-can-download-td863i20.html#a900).

As the [production docs](https://github.com/foodcoops/foodsoft/blob/master/doc/SETUP_PRODUCTION.md) mention, documentation is not very abundant. This wiki page gives some pointers.

If you'd like to run Foodsoft in production, you most likely want to start a food cooperative or are already part of one. You've seen Foodsoft, and are ready to start using it. [Read about the options](https://foodcoops.net/foodsoft-hosting/). This page is about running Foodsoft yourself.

Some different options are discussed here, then there are some general remarks to think about.

## Docker

This is currently the recommended deployment method. Foodsoft's [`SETUP_PRODUCTION`](https://github.com/foodcoops/foodsoft/blob/master/doc/SETUP_PRODUCTION.md) document explains the details. You can also learn from the [foodcoops.net setup](https://github.com/foodcoops/foodcoops.net) and [preliminary vokomokum setup](https://github.com/vokomokum/vkmk-deploy).

## Ansible

We maintain an [Ansible role](https://github.com/foodcoops/ansible-role-foodsoft) if you need automated setup. You can use this role for single coop and [multi coop](https://github.com/foodcoops/foodsoft/wiki/Multi-tenancy) installations.

## Co-op Cloud

There is a recipe available on [git.coopcloud.tech/coop-cloud/foodsoft](https://git.coopcloud.tech/coop-cloud/foodsoft). More info on [coopcloud.tech](https://coopcloud.tech).

## YunoHost

A [YunoHost](https://yunohost.org/) package is being maintained and available for use. YunoHost is a project that works to make self-hosting more accessible. Please learn more about this package over at [the repository](https://github.com/YunoHost-Apps/foodsoft_ynh) and the [forum thread](https://forum.yunohost.org/t/community-app-foodsoft-software-to-manage-a-non-profit-food-coop/8615).

## Shared and dedicated hosting

Foodsoft is also being run on a webserver without a virtual machine. This could be on a shared host (like Dreamhost, [like this](http://blog.micahchalmer.net/blog/2012/dreamhost-shared-hosting-rbenv)), or a dedicated physical or virtual server. A good option is [Passenger](http://phusionpassenger.com/) with [RVM](http://rvm.io/) (see, for example, foodcoop-adam's [install guide](https://github.com/foodcoop-adam/foodsoft/wiki/Deployment))

## Turnkey Linux Foodsoft appliance

To run Foodsoft on a virtual machine, you can use the [Turnkey Linux Foodsoft appliance](http://www.turnkeylinux.org/foodsoft) ([install help](http://www.turnkeylinux.org/docs/installation-appliances-virtualbox)). This is relatively easy, but currently only provides an older version of Foodsoft.

## On sending mail

Foodsoft needs to send emails (at the very least, to reset passwords). With all the spam-combat-techniques, it can be challenging to run your own internet-facing mail server, it may be easier to use your internet access/service provider's (or Google, if you use GMail).

## [Howto](https://github.com/foodcoops/foodsoft/wiki/FoodSoft-auf-Uberspace-installieren) deploy the Foodsoft on a german shared webhosting service
Please see the [CHANGELOG.md](https://github.com/foodcoops/foodsoft/blob/master/CHANGELOG.md) for all introduced changes.


## (upcoming)

To be reviewed:
* Fix setting the ArticlePrice only for one order ([#778](https://github.com/foodcoops/foodsoft/pull/778))

## Foodsoft 4.8.1

Some bugs has been fixed, some notable changes are:

* The feedback form ([9c81aa3](https://github.com/foodcoops/foodsoft/commit/9c81aa3b7e3b4b045ab32ba58a9b653458382169)) has been removed as it has been often mistaken for foodcoop specific support things. Please consider sending us feedback via the [foodsoft-forum](https://forum.foodcoops.net/).
* invoice attachments have been migrated to active storage ([0ff74e8](https://github.com/foodcoops/foodsoft/commit/0ff74e8a46c1c46be1574f74f4365f2e6870a386)). This hopefully improves the performance issues in [#1037](https://github.com/foodcoops/foodsoft/issues/1037).
  Please make sure you have a valid storage configuration / docker volume setup, as attachments will no longer persists in the database, but the filesystem. (See notes on 4.8 Actiontext)

## Foodsoft 4.8
(09.09.2023)

Notable changes that require adjustment on the app_config.yml:

* [Specify an URL to redirect after logout via settings #989](https://github.com/foodcoops/foodsoft/pull/989)
  ```
    # URL to redirect to after logging out
    # logout_redirect_url: https://foodcoop.test
  ```

* [feat: Disable member list via configuration #990](https://github.com/foodcoops/foodsoft/pull/990)
  ```
    # When enabled only administrators can access the member list.
    #disable_members_overview: true
  ```

* [Introduce Message Formatting with Actiontext Trix Editor #1013](https://github.com/foodcoops/foodsoft/pull/1013)  
  The messaging system now supports rich text fields with attachments.
  Please note that some attachments may now start to be stored in `storage/`. When making a backup or transferring data from one host to another, please make sure to include this. Note that when using Docker, a named volume will be created, unless you mount another volume at `/usr/src/app/storage`.
  If you want to purge them regular, configure e.g. `attachment_retention_days: 365` in your `config/app_config.yml`.

## Foodsoft 4.7.1
(31 December 2020)

* Fix minor navigation glitch ([78c4ebc](https://github.com/foodcoops/foodsoft/commit/78c4ebcb4b61891e13d3dbb9f07c34ad88c41f4a))
* Fix legacy tasks without user ([beaca7d](https://github.com/foodcoops/foodsoft/commit/beaca7d384bf9c9a9c5275ac7d81bb012374372e))
* Fix GroupOrder update timestamp ([3d5043f](https://github.com/foodcoops/foodsoft/commit/3d5043fd052f79b33f8cae2ea3a5cc81ee972ba5))
* Fix searching in external database ([4043433](https://github.com/foodcoops/foodsoft/commit/4043433539f34b880bec8826d2f29f9137412ef4))

## Foodsoft 4.7.0
(11 September 2020)

* Add download for articles
* Add search to balancing page (#651)
* Fix to not allow changes to settled orders (#614)
* Fix to improve ordering on smaller screens (#668)
* Fix to not show deleted shared suppliers
* Fix for anchor links in wiki
* Fix to show private messages in index pages (#106)
* Fix to only show started orders in member ordering
* Allow to copy articles (#541)
* Allow making public messages private (#625)
* Allow reverting financial transactions ([ff76fa](https://github.com/foodcoops/foodsoft/commit/ff76fa60c037dc5f5f69ee18f7677c5a723466d5))
* Send mails to suppliers in the default language
* Do not show deleted users as group members (#587)
* Show associated group when sending messages (#559)
* CSV download for ordergroups ([71fd6f](https://github.com/foodcoops/foodsoft/commit/71fd6f2a244566f97af7982cb170abdba4d12283))
* Speedup sync ([#610](https://github.com/foodcoops/foodsoft/pull/610))
* Improve usability when ordering ([#552](https://github.com/foodcoops/foodsoft/pull/552))
* Show the sitemap on the Wiki index
* Better support for a pickup day, including PDFs with all orders and a pickups role
* Add transport costs per order, which can be distributed over members
* Add financial types and classes (TODO shortly explain what it is used for)
* Add bank accounts, including importing transactions
* Add financial links (TODO shortly explain what it is used for)
* Allow creating transactions for ordergroups with a custom field ([a3defc](https://github.com/foodcoops/foodsoft/commit/a3defc54632f77ae4349370b0c0f1793c47df942))
* Allow more than 20 page versions in the wiki
* Add polls plugin
* Folders for the documents plugin ([dc94e9](https://github.com/foodcoops/foodsoft/commit/dc94e9813811cc9eb7d9b7a29a6eac93a37c293d))
* Allow moving of documents
* New printer job queue plugin, to easily print documents from within Foodsoft
* Initial work an API, so that external applications can work with Foodsoft

## Foodsoft 4.6
(10 November 2017)

* Foodsoft can now be used in the Spanish language ([3b18dc](https://github.com/foodcoops/foodsoft/commit/3b18dc75325a4a7d504dccbb29bf103af7cf72d2), [#525](https://github.com/foodcoops/foodsoft/pull/525))
* A [Docker image](https://hub.docker.com/r/foodcoops/foodsoft/) for production use ([#482](https://github.com/foodcoops/foodsoft/pull/482), [#497](https://github.com/foodcoops/foodsoft/pull/497))
* Allow to send order PDF automatically on specified closing time ([#488](https://github.com/foodcoops/foodsoft/pull/488), [#495](https://github.com/foodcoops/foodsoft/pull/495), [#515](https://github.com/foodcoops/foodsoft/pull/515))
* The [documents plugin](https://github.com/foodcoops/foodsoft/blob/master/plugins/documents/README.md) is now included by default ([#514](https://github.com/foodcoops/foodsoft/pull/514))
* A [new plugin](https://github.com/foodcoops/foodsoft/blob/master/plugins/discourse/README.md) to integrate login with [Discourse](https://www.discourse.org/) forum software ([#478](https://github.com/foodcoops/foodsoft/pull/478), [#502](https://github.com/foodcoops/foodsoft/pull/502))
* Improved user-interface for selecting who to send a message to ([#506](https://github.com/foodcoops/foodsoft/pull/506))
* You can now create a wiki page called _Dashboard_ to show on top of the dashboard ([#519](https://github.com/foodcoops/foodsoft/pull/519))
* A new view for showing unpaid invoices ([#520](https://github.com/foodcoops/foodsoft/pull/520))
* User, supplier, ordergroups and invoices can now receive custom fields in the app configuration ([#516](https://github.com/foodcoops/foodsoft/pull/516))
* Cleaner message replies when received by email ([#504](https://github.com/foodcoops/foodsoft/pull/504))
* Better support for running Foodsoft in a sub-path ([#500](https://github.com/foodcoops/foodsoft/pull/500))
* Sort workgroup tasks by name ([#487](https://github.com/foodcoops/foodsoft/pull/487))
* Allow plugins to create links to financial transactions ([#517](https://github.com/foodcoops/foodsoft/pull/517))
* The license has been changed to AGPL ([#513](https://github.com/foodcoops/foodsoft/pull/513)).
* Fix foodcoop price calculation when changed in database ([#506](https://github.com/foodcoops/foodsoft/pull/506))
* Fix to notify users of tasks ([#494](https://github.com/foodcoops/foodsoft/pull/494))
* Fix to not show deleted users in forms ([#486](https://github.com/foodcoops/foodsoft/pull/486))
* Fix to include stock articles in groups document ([#478](https://github.com/foodcoops/foodsoft/pull/478))

Please note that support for deployment with Capistrano has been removed ([#491](https://github.com/foodcoops/foodsoft/issues/491)).

## Foodsoft 4.5.2
(14 April 2017)

* The messages plugin can now receive replies by email when setup ([#459](https://github.com/foodcoops/foodsoft/pull/459))
* Add _Copy_ button for settled orders ([#383](https://github.com/foodcoops/foodsoft/issues/383))
* Fix to not send messages to deleted users ([462](https://github.com/foodcoops/foodsoft/pull/462))
* Fix to allow adding an invoice to finished orders ([925727](https://github.com/foodcoops/foodsoft/commit/925727d3ae8122c50af0f8dfd5b2039f7eeb37a7))
* Fix to make sure new periodic tasks aren't done ([#454](https://github.com/foodcoops/foodsoft/pull/454))
* Fixes for several security vulnerabilities

## Foodsoft 4.5.1
(12 August 2016)

* Fix adding articles in the delivery and receive screens ([d06a9e](https://github.com/foodcoops/foodsoft/commit/d06a9ed3f06d2cb282b7e7724d7b67812c410b61))
* Fix overview of all wiki pages ([bd22da](https://github.com/foodcoops/foodsoft/commit/bd22da50a667e5fff515377711ac687435be8098))

## Foodsoft 4.5.0
(28 June 2016)

* Improve Docker setup. ([#399](https://github.com/foodcoops/foodsoft/issues/399))
* Speedup generation of most PDFs ([#433](https://github.com/foodcoops/foodsoft/issues/433))
* New plugin for working with current orders (closed but not finished) ([#373](https://github.com/foodcoops/foodsoft/issues/373))
* New plugin for sharing documents ([#353](https://github.com/foodcoops/foodsoft/issues/353))
* Allow attaching an image or PDF to an invoice ([#345](https://github.com/foodcoops/foodsoft/issues/345))
* Add an expected delivery / pickup date to orders ([#355](https://github.com/foodcoops/foodsoft/issues/355))
* Add an optional box-fill phase to orders ([#387](https://github.com/foodcoops/foodsoft/issues/387))
* Add color marking to items in group orders that have missing items ([#365](https://github.com/foodcoops/foodsoft/issues/365))
* Allow ordering articles for stock as part of a regular order (alternative for deliveries)
* Allow ordergroups to have a break period (like holiday) ([#404](https://github.com/foodcoops/foodsoft/issues/404))
* Add message groups ([#402](https://github.com/foodcoops/foodsoft/issues/402))
* Add message threads ([#394](https://github.com/foodcoops/foodsoft/issues/394))
* Add invoice role for submitting invoices ([1315103](https://github.com/foodcoops/foodsoft/commit/1315103))
* Improvements for wiki pages ([#419](https://github.com/foodcoops/foodsoft/issues/419), [#420](https://github.com/foodcoops/foodsoft/issues/420))
* Allow disabling invitation functionality ([#416](https://github.com/foodcoops/foodsoft/issues/416))
* Allow adding all ordergroups when creating multiple financial transactions ([#414](https://github.com/foodcoops/foodsoft/issues/414))
* Allow message replies using emails ([4e35e2d](https://github.com/foodcoops/foodsoft/commit/4e35e2d))
* User-interface improvements ([#417](https://github.com/foodcoops/foodsoft/issues/417), [#411](https://github.com/foodcoops/foodsoft/issues/411), [#392](https://github.com/foodcoops/foodsoft/issues/392), [#391](https://github.com/foodcoops/foodsoft/issues/391), [#388](https://github.com/foodcoops/foodsoft/issues/388), e.a.)
* Soft-delete users to fix some problems ([#386](https://github.com/foodcoops/foodsoft/issues/386), [#406](https://github.com/foodcoops/foodsoft/issues/406))
* Show error pages in regular layout when possible ([#375](https://github.com/foodcoops/foodsoft/issues/375))
* Fix some problems with stock articles
* Fix order schedule not being able to be cleared
* Fix unicode characters in PDF documents

If you've used the Docker configuration before, please make sure to delete
the old files (`sudo rm -Rf tmp/* log/*`) and rebuild the container with
`docker-compose build`.

## Foodsoft 4.4.1
(5 Jun 2015)

* Fix external dependency causing installation failure ([#369](https://github.com/foodcoops/foodsoft/pull/369))

## Foodsoft 4.4.0
(15 May 2015)

* Let upload provide same functionality as shared database sync ([#113](https://github.com/foodcoops/foodsoft/issues/113), [#361](https://github.com/foodcoops/foodsoft/pull/361))
* Read Excel and Openoffice spreadsheets in upload ([#113](https://github.com/foodcoops/foodsoft/issues/113), [#361](https://github.com/foodcoops/foodsoft/pull/361))
* Allow to add text to login page using wiki (edit `Public_frontpage`)
* Add expansion variables for footer and wiki pages
* Enable editing of recurring tasks ([#152](https://github.com/foodcoops/foodsoft/issues/152))
* Show only suppliers with articles for new orders ([#347](https://github.com/foodcoops/foodsoft/pull/347))
* Show recipients of messages ([#354](https://github.com/foodcoops/foodsoft/pull/354))
* Allow to open an order based on a previous one ([#348](https://github.com/foodcoops/foodsoft/pull/348))
* Allow to send message to people who ordered ([#350](https://github.com/foodcoops/foodsoft/pull/350))
* Remember when user was last active ([#357](https://github.com/foodcoops/foodsoft/pull/357))
* Use icons for permissions
* Improve header and footer in PDFs
* Get rid of last empty page in PDFs
* Add [uservoice](http://uservoice.com) plugin for gathering user feedback ([#333](https://github.com/foodcoops/foodsoft/pull/333))
* Fix message mails not always being delivered by setting sender ([#349](https://github.com/foodcoops/foodsoft/pull/349))
* Fix sync when unit has no name ([#337](https://github.com/foodcoops/foodsoft/issues/337))
* Fix updating profile when user has no ordergroup 
* Fix deleted ordergroups being shown ([#362](https://github.com/foodcoops/foodsoft/issues/362))

## Foodsoft 4.3.0
(30 Dec 2014)

* Allow to edit address from user profile ([#332](https://github.com/foodcoops/foodsoft/pull/332))
* Cleanup groups in user profile screen ([bf6a31](https://github.com/foodcoops/foodsoft/commit/bf6a31a03288c37d20f67a714e83d638fb80c98a))
* Allow admins to login as a different user ([#323](https://github.com/foodcoops/foodsoft/pull/323))
* Hide message preferences when messages are disabled ([618856](https://github.com/foodcoops/foodsoft/commit/6188567931027531c5b8466174d288b2c22e6f2f))
* Allow to specify an order schedule for new orders ([#329](https://github.com/foodcoops/foodsoft/pull/329))
* Allow to configure how many weeks tasks are scheduled upfront ([#324](https://github.com/foodcoops/foodsoft/pull/324))
* Allow account balance to become really large or small ([#332](https://github.com/foodcoops/foodsoft/issues/322))
* Plugins moved to a new directory ([#330](https://github.com/foodcoops/foodsoft/pull/330))

## Foodsoft 4.2.0
(14 Oct 2014)

* Allow foodcoops to configure their settings ([#298](https://github.com/foodcoops/foodsoft/pull/298))
* Allow foodcoops to add a CSS style ([#306](https://github.com/foodcoops/foodsoft/pull/306))
* Allow foodcoops to enter a tracking code for web statistics ([#331](https://github.com/foodcoops/foodsoft/pull/311))
* Times are now shown in the foodcoop's timezone ([#282](https://github.com/foodcoops/foodsoft/issues/282))
* Synchronisation improvements: category matching + full assortment sync ([#287](https://github.com/foodcoops/foodsoft/pull/287))
* Fix strange characters in text mails (don't escape HTML) ([0b08d46](https://github.com/foodcoops/foodsoft/commit/0b08d461fa8d2e9e78aeb5fc5ed037415e901e29))
* Allow to set page break options for each document ([790a6b1](https://github.com/foodcoops/foodsoft/commit/790a6b19723f8a395c0d668d719b94c2b6af644f))
* Allow to receive >200 articles ([#305](https://github.com/foodcoops/foodsoft/pull/305))
* Show articles ordered by members but not by foodcoop dimmed in receive ([8913ad6](https://github.com/foodcoops/foodsoft/commit/8913ad615cd462532341fcba63c04ec418c48fe7))
* Order articles by number then name in Fax PDF and receive (for easier checking) ([e61c3c9](https://github.com/foodcoops/foodsoft/commit/e61c3c9267ba4c60a863da7687bf782fff91d71f))
* Show message when errors occur in dynamic interaction (ajax) ([#300](https://github.com/foodcoops/foodsoft/issues/300))

## Foodsoft 4.1.0
(24 June 2014)

* Add pdf configuration options for fontsize, pagesize and -breaks ([#274](https://github.com/foodcoops/foodsoft/pull/274))
* Performance improvement: zero quantities are not stored anymore, which is especially noticable in large order lists. ([#273](https://github.com/foodcoops/foodsoft/pull/273))
* The potentially dangerous 'settle directly' button was moved to the order's balancing screen. ([#276](https://github.com/foodcoops/foodsoft/pull/276))
* New screen to view all transactions ([#285](https://github.com/foodcoops/foodsoft/pull/285))
* Extract message system to plugin ([#271](https://github.com/foodcoops/foodsoft/pull/271))
* Cleanup email footer ([#269](https://github.com/foodcoops/foodsoft/pull/269))
* Cleanup website footer ([#295](https://github.com/foodcoops/foodsoft/pull/295))
* Use member language when sending mails ([71a922a](https://github.com/foodcoops/foodsoft/commit/71a922a034f8d8b5f7d4025b0c710c10f214b6d8))
* Be more intelligent when parsing units during shared database sync (using [ruby-units](https://github.com/olbrich/ruby-units)) ([#272](https://github.com/foodcoops/foodsoft/pull/272))
* Give articles that will be ordered but have a shortage a different colour ([#293](https://github.com/foodcoops/foodsoft/pull/293))
* Add order fax CSV in addition to PDF ([#270](https://github.com/foodcoops/foodsoft/pull/270))
* Add configuration for default language ([#264](https://github.com/foodcoops/foodsoft/pull/264))
* Make apple points optional ([#266](https://github.com/foodcoops/foodsoft/pull/266))
* Allow 500 items per page ([#265](https://github.com/foodcoops/foodsoft/pull/265))
* Cleaner and expanded show supplier view ([#262](https://github.com/foodcoops/foodsoft/pull/262))
* External database user-interface tweaks ([#261](https://github.com/foodcoops/foodsoft/pull/261))
* Cleanup form for creating a new order ([#263](https://github.com/foodcoops/foodsoft/pull/263)
* Fix member ordering on Internet Explorer 11+ ([ca3cfc4](https://github.com/foodcoops/foodsoft/commit/ca3cfc48b1627e847f3052175979a7a24d7eef01))
* Don't wrap around number when displaying currency ([bb9269](https://github.com/foodcoops/foodsoft/commit/bb9269f755e2ba340e548a59ba8d011a1ab79278))
* Fix sort order in orders overview ([8853b3](https://github.com/foodcoops/foodsoft/commit/8853b3efdb75d97692a104f90ff6f831d424db5a))

## Foodsoft 4.0.0
(24 Feb 2014)

*Note:* when you value stability, please wait for foodsoft 4.1.0.

This release has exactly the same functionality as foodsoft 3.3.0, but it uses a different version of the underlying framework, Ruby on Rails. It might have small issues here and there, please report it when you come across anything unusual.

* Upgrade to Rails 4 ([#214](https://github.com/foodcoops/foodsoft/issues/214))

## Foodsoft 3.3.0
(24 Feb 2014)

* New improvements the stock section.
* New receive screen for redistributing articles when the order is closed. Members with orders and finance permission are now able to change the amount received, and redistribute that over the members. ([#222](https://github.com/foodcoops/foodsoft/pull/222))
* Amounts received by ordergroups can now be edited directly in the ordergroup and article list. ([#255](https://github.com/foodcoops/foodsoft/pull/255))
* Redesigned article edit dialog. ([#218](https://github.com/foodcoops/foodsoft/pull/218))
* Do not offer to add deleted articles in the balancing screen. ([#240](https://github.com/foodcoops/foodsoft/pull/240))
* Work nicely with browsers remembering passwords. ([#231](https://github.com/foodcoops/foodsoft/pull/231))
* Add RSS feed for wiki updates (navigate to Wiki -> All pages). ([#225](https://github.com/foodcoops/foodsoft/pull/225))
* Clearer error message when a wiki page contains a syntax error. ([#230](https://github.com/foodcoops/foodsoft/pull/230))
* More graceful response on access denied errors. ([#244](https://github.com/foodcoops/foodsoft/pull/244))
* Touch devices are now better supported. ([#357](https://github.com/foodcoops/foodsoft/pull/257))
* Added some missing translations.
* Other small fixes.

## Foodsoft 3.2.2
(10 Jan 2014)

* Bugfix: fix broken password reset form.

## Foodsoft 3.2.1
(30 December 2013)

* Security hotfix: existing users could leverage admin privileges.

## Foodsoft 3.2.0
(16 December 2013)

It's been a year since the previous release. Much has changed. Big changes have been:
* Translations to English, Dutch and French.
* Improved usability of delivery creation.
* The possibility to extend foodsoft with plugins (the wiki is now optional).
* Article search in the ordering screen.
* Foodcoops can choose to use full names and emails instead of nicknames.
* Foodcoops that don't use prepaid can set their minimum ordergroup balance below zero.
* Group and article PDFs now show articles ordered but not received in grey.
* Upgrade to Rails 3.

When you upgrade, be sure to review [`config/app_config.yml.SAMPLE`](https://github.com/foodcoops/foodsoft/blob/9b92d6ff10f9e1010120cfe09a967a5d71f1cda6/config/app_config.yml.SAMPLE). When you're running multiple foodcoops from a single installation, check your rake invocations as the syntax is now <tt>rake multicoops:run **TASK=**db:migrate</tt>

## Foodsoft 3.1.1
(20 July 2012)
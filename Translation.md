Adapting software for multiple languages consists of three areas:

1. **Internationalisation** (i18n) - adding support in the software to lookup texts. This is mostly a programmer’s job.
3. **Translation** - translating texts and phrases to different languages. This is a translator’s job.
2. **Localisation** (l10n) - supporting different number formats, currencies, date representations, etc.

## Translators
You can work on translations using [crowdin](http://www.crowdin.com/) in [the foodsoft project](https://crowdin.com/project/foodsoft) ([sign up](https://crowdin.com/join) to edit). Translation updates can be [seen directly here](https://app.foodcoops.net/latest/demo/login?locale=ach), [look here for credentials](https://foodcoops.net/demo/#main-version), and they can also be edited in-place ([in-context localization](https://crowdin.com/page/in-context-localization)). (Note that you may need to disable some tracking protection for login to work here, sorry for that.)

Translating software can be tricky, as texts are often very short, sometimes with an unclear context. Please read the [translation notes](Translation-notes), and feel free to add to them.

## Developers
**note** we’ve recently moved from localeapp to crowdin, this section is a work in progress.

Translations live in the files `config/locales/:lang.yml`. and plugins have their own counterparts. For some hints on moving from texts in templates to internationalized texts, please see [translating templates](Translating-Templates).

When adding a new string, it should appear in crowdin as well (if not, we may need to change some settings). When translations are added in the source, they probably need to be imported in crowdin as well. This can be done by adding the keys manually (using the crowdin web interface), or re-importing the whole file (but DO CHECK that you don’t overwrite updated translations!!). Then pull changes so that the files contain what is returned from crowdin, which may have different whitespace and such than your edit. We’d like to keep it clean.

In the past, we’ve discussed about our previous workflow using localeapp [on our mailing list](http://foodsoft.274.s1.nabble.com/Workflow-of-translations-if-adding-text-to-views-td58.html).

## Related links
* Issues: [#84](https://github.com/foodcoops/foodsoft/issues/84) on i18n and English, [#31](https://github.com/foodcoops/foodsoft-archive/issues/31) on cleaning i18n [foodcoop-adam#1](https://github.com/foodcoop-adam/foodsoft/issues/1) on Dutch
* [[Translation-notes]] and [[Translating-Templates]]
* In old versions of foodsoft, the current language can be changed in application_controller.rb#147 (`I18n.locale = :en`).
* Helpful online tools
  * search in an [open source translation memory](http://littlesvr.ca/ostd/translatestring.php)
  * [Google translate](http://translate.google.com/)
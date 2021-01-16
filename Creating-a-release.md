## Steps
* Plan
  * Create milestone
  * Select bugs to target
  * Pick freeze date, after which no big changes occur until release
  * Pick release date (and update milestone)
  * Start writing [[release notes]]
* Communicate to mailing-list foodsoft-dev@
  * Timeline
  * Invite translators
    (and make sure Crowdin is up-to-date - should be automatic, but if not: `crowdin upload -b master --tree`)
  * Invite testers
  * Ask if there are important things to include in the release notes
* Merge, test, check, double check
* At release date
  * Merge any new translations in the source tree (run `script/crowdin-pull`, commit changes but not new files)
  * Make sure tests are ok (GitHub actions)
  * Finalise release notes and update[`CHANGELOG.md`](https://github.com/foodcoops/foodsoft/blob/master/CHANGELOG.md)
  * Bump [`VERSION`](https://github.com/foodcoops/foodsoft/blob/master/VERSION) (use `X.Y.Z` version number)
  * Commit with message "_Bumped new version: X.Y.Z_"
  * Optionally, tag `vX.Y.Z-rc[0-9]*` if you would like to test the release candidate with [Docker](https://hub.docker.com/r/foodcoops/foodsoft/builds/).
  * Tag `vX.Y.Z`
  * Update tag `latest-release` (for download links)
  * Remove the image that is tagged with the obsolete `release-latest` tag (see [#796](/foodcoops/foodsoft/issues/796)). Afterwards, remove this note.
  * Bump VERSION file to `vX.Y.99`, commit with message "_continue development after release_" to `master`.
  * Check tags `latest-release`, `X.Y.Z` and `X.Y` are building on [Docker](https://hub.docker.com/r/foodcoops/foodsoft/builds/)
* Announce
  * on mailing-list foodsoft-announce@
  * on [Twitter](https://twitter.com/foodsoftdev)
  * on [sourceforge news](https://sourceforge.net/p/foodsoft/news/)
  * on other places, if you like
* Celebrate!

Example: [#196](https://github.com/foodcoops/foodsoft/issues/196), [3.2 milestone](https://github.com/foodcoops/foodsoft/issues?milestone=2&state=closed), [-dev announcement](http://foodsoft.51229.x6.nabble.com/upcoming-foodsoft-3-2-0-release-td288.html), [release announcement](http://foodsoft.51229.x6.nabble.com/Foodsoft-3-2-0-released-td314.html).
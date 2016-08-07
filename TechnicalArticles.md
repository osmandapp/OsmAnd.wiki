
Try pandoc!

pandoc --from mediawiki --to markdown_github

  from
to

1.  summary Creating a consistent user experience
2.  sidebar Sidebar

Creating a Consistent User Experience
-------------------------------------

Usability of our complex features is decisively enhanced by wording and good translations, and as much consistency as possible. It is worth thinking about many expressions or sentences for a little while :-)

Please try to adhere to the following points and conventions:

-   (1) Consistent Wording:\*

Use only \_one\_ expression for a certain feature, do not mix two possible expressions. Examples:

` * check for existing expressions and re-use them in new strings, also in translations,of course`
` * use `“`navigation`”`, not `“`routing`”`, throughout.`
` * use `“`tracking`”`, not `“`monitoring`”
` * understand that `“`position`”` is where you are, while `“`location`”` refers to arbitrary points`
` * use `“`destination`”`, not `“`target`”
` * use `“`speed`”`, not `“`velocity`”
` * know the difference between `“`elevation`”` and `“`altitude`”
``  * It is ` ``“`OsmAnd`”`` ` now, not ` ``“`Osmand`”`` ` any more :-) ``

-   (2) Authoring Text:\*

` * Moreover, please try to re-use existing string constants as much as possible, it is good for memory and performance  :-)`
` * When changing existing strings, please double-check with _all_ their occurrences in the code`
` * In general, please be short and precise. EVERY word you write should convey _necessary_ information, so be as precise and as short as possible. Unnecessary text clutters screens without helping much.`
` * Please double-check appearance of wording in the app, in particular in low-density devices. Too many line breaks, cut-off text or blown-up menu buttons may make a screen almost unusable.`
` * In some cases there are conventions, which may be worth checking, rather than `“`inventing` `something`”`... So if 99% of commercial navigation systems in your language announce `“`you` `have` `reached` `your` `destination`”`, then using `“`you` `have` `arrived` `at` `where` `you` `wanted` `to` `go`”` may not be the best of choices ...  :-)`
` * Clearly mark all features which require Internet access with the expression `“`online`”

-   (3)\* A note about rendering: The appearance our default renderer creates has been tested at a multitude of map locations, with many devices, and under very different light conditions. “Spontaneous improvements” to the renderer are almost always questionable, may at least require more investigation and testing than you may think ... :-)

1.  summary This page is about how to provide translated strings for the OsmAnd Android application
2.  sidebar Sidebar

How to Translate \`OsmAnd\` - We Need Your Assistance!
======================================================

We very much appreciate your help providing translations for \`OsmAnd\`! Provideing translations is not very complicated, the preferred way to provide string transaltions is described here: [<http://translate.osmand.net/engage/osmand>].

Additional Information
======================

  [<http://translate.osmand.net/engage/osmand>]: http://translate.osmand.net/engage/osmand
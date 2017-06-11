For testing purposes, it's a good idea to have a set of (preferably few) features providing a wide variety of different fixture features.

You can update the list by running `node cli/generate-test-fixtures.js`.

| | Multiple categories | <abbr title="Whether fine channel aliases are defined">Fine channels</abbr> | <abbr title="Whether switching channel aliases are defined">Switching channels</abbr> | <abbr title="Whether there are heads defined">Heads</abbr> | <abbr title="Whether there is at least one channel that is used in different modes">Reused channels</abbr> | <abbr title="Fine channel used in a mode before its coarse channel">Fine before coarse</abbr> | <abbr title="Channel list of a mode contains null, so it has an unused channel">`null` channels</abbr>
|-|-|-|-|-|-|-|-
[*american-dj* **Revo 4 IR**](https://github.com/FloEdelmann/open-fixture-library/blob/master/fixtures/american-dj/revo-4-ir.json) | :x: | :x: | :white_check_mark: | :white_check_mark: | :x: | :x: | :x:
[*cameo* **Thunder Wash 600 W**](https://github.com/FloEdelmann/open-fixture-library/blob/master/fixtures/cameo/thunder-wash-600-w.json) | :white_check_mark: | :x: | :x: | :white_check_mark: | :white_check_mark: | :x: | :x:
[*eurolite* **LED TMH-18**](https://github.com/FloEdelmann/open-fixture-library/blob/master/fixtures/eurolite/led-tmh-18.json) | :x: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: | :x: | :x:

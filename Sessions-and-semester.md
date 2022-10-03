In **Schedule Maker** and **Course Schedule** page, there is an option where you can select the current academic session and year.

The value is hardcoded in `constants.dart` file. If you founf that the value is outdated, feel free to tag me on issue or submit PR to fix it.

Shown below is snippet from the constants.dart file.

```dart
const List<String> kSessions = ['2020/2021', '2021/2022', '2022/2023'];
const String kDefaultSession = '2021/2022';
```

* `kSessions`: List of sessions that is available, usually it follow this pattern `[Past session, current session, next session]`. Try to limit to **three** values only.
* `kDefaultSession`: The current academic session.
* `kDefaultSemester`: The current semester. (eg: 1/2/3)

## When to update

The best time to change the value is in the **intersem** vacation. In this time usually the prereg will open for students to arrange schedule.

New build and publish is necessary.

## Future implementation

I might consider to implement **Remote Config** to update the sessions and semester value. So, we don't need to issue a new update for just a small changes.
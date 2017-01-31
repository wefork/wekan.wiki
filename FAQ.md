## What was Wekan fork / Wefork?

After 2016-09-02 there were no pull requests reviewed and integrated for nearly 2 months. At 2016-10-20 Wekan community created fork and started merging many bugfixes and new features into Wefork. 2017-01-29 Wekan main developer @mquandalle gave access to Wekan and at 2017-01-31 @xet7 started merging Wefork back to Wekan.

## Why many switched to Wefork?

Wefork included many bugfixes and features. We were not aware of any other actively maintained forks of Wekan.

## Who uses Wefork?

- [Sandstorm](https://sandstorm.io) developers have direct commit access and have committed to maintaining it for their Open Source users and Enterprise customers.
- For original Wekan, there has been feature requests from individuals, and also from corporate users that use Wekan behind their firewall, installed locally for data privacy reasons.

## Where is all Wefork info currently?

[README - Links to Wekan fork announcement, roadmap, Rocket.Chat chat, supported platforms.](https://github.com/wefork/wekan)

## Where is latest code?

Latest code is in devel branch. Merges to master are done during releases, although some use devel version in production also. See [issue about master and devel branch](https://github.com/wefork/wekan/issues/34).

## Is there a plugin system?

Some contributor could look at that. Anyway, with or without it, there will settings option to enable or disable features in settings. Some platforms like Sandstorm turn those features off that Sandstorm platform already provides.

## How you can help in adding features

1) Check if the feature is already at [Wekan issues](https://github.com/wekan/wekan/issues) or [Wefork issues](https://github.com/wefork/wekan/issues). Wefork issues will be moved to Wekan issues.

2) If not, create new Wekan issue. Please add info about:

- Already existing original Wekan project issues, pull requests, existing code repos somewhere, forum discussions etc.
- Text description or image how the feature should work.
- Links to previous discussion about it on original Wekan forums or elsewhere.
- If possible, links to documentation that would help in implementing feature.

3) If you'd like to try to implement feature

- Assign issue to yourself.
- When you have progress on issue, add comment to that issue.
- Add pull request against `devel` branch, and reference that issue. Add more commits to same pull request when you have more progress.
- When @xet7 or somebody else have reviewed and tested it, and @dwrencha has checked does it need to be turned off on Sandstorm, it becomes part of official version.
- Then @xet7 or somebody else will close the issue.

4) If you're a new developer, check out the [Developer Docs](dev_docs)

If you find that you don't have time to implement feature, please add details how far you got during implementation and add your work-in-progress code as pull request, and unassign yourself from issue.

There is no problem adding optional features that can be turned on and off in Settings.

## Do you accept donations or sponsors for features to motivate developers?

Yes, please come to our [Rocket.Chat][rocket_chat] to discuss details.

[rocket_chat]: https://chat.indie.host/channel/wekan
[dev_docs]: https://github.com/wefork/wekan/wiki/Developer-Documentation
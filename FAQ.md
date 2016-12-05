## What is Wekan fork / Wefork?

Wefork was created because there were no pull requests reviewed and integrated at original [Wekan git repo](https://github.com/wekan/wekan) for some months. We are happy to merge back if main developer @mquandalle becomes more active.

## Why you should use Wefork?

Wefork includes many bugfixes and features. We are not aware of any other actively maintained forks of Wekan.

## Who uses Wefork?

- [Sandstorm](https://sandstorm.io) developers have direct commit access and have committed to maintaining it for their Open Source users and Enterprise customers.
- For original Wekan, there has been feature requests from individuals, and also from corporate users that use Wekan behind their firewall, installed locally for data privacy reasons.

## Why some are still not using Wefork?

They are waiting for some platforms or features to be added.

## Where is all Wefork info currently?

[README - Links to Wekan fork announcement, roadmap, Rocket.Chat chat, supported platforms.](https://github.com/wefork/wekan)

## Where is latest code?

Latest code is in devel branch, and it's currently used on production. See also [issue about master and devel branch](https://github.com/wefork/wekan/issues/34).

## Is there a plugin system?

Some contributor could look at that. Anyway, with or without it, there will settings option to enable or disable features in settings. Some platforms like Sandstorm turn those features off that Sandstorm platform already provides.

## How you can help in adding features

1) Check if the feature is already on the roadmap or [Wefork issues](https://github.com/wefork/wekan/issues)

2) If not, create new Wefork issue. Please add info about:

- Already existing original Wekan project issues, pull requests, existing code repos somewhere, forum discussions etc.
- Text description or image how the feature should work.
- Links to previous discussion about it on original Wekan forums or elsewhere.
- If possible, links to documentation that would help in implementing feature.

3) General tips for new developers

- Install Wekan fork from source to your computer.
- Read Wekan fork source code.
- Ask questions at our [Rocket.Chat][rocket_chat]. You can ask anything, we are here to help.
- Read Meteor documentation.
- Keep list of your contributions on your personal website.
- Keep track of time it takes to implement each part of a feature, so you can estimate what time it would take to implement similar feature. After implementing feature, review your estimate was it correct, make improvements to your process and estimates, also keeping enough time allocated in estimate if something is harder to implement. Employers look for coders with proven track record.
- Work and concentrate on one issue at a time and finish it, before moving to other issue.
- You can ask for comments from others, but usually those feature requests are clearly defined how they should work. You can place those Settings options there where it seems most logical for you.
- You are free to select what feature to work on.
- Main point is to be friendly to those commenting of your code, and incorporate those suggestions that make most sense.

4) If you'd like to try to implement feature

- Assign issue to yourself.
- When you have progress on issue, add comment to that issue.
- Add pull request against devel branch, and reference that issue. Add more commits to same pull request when you have more progress.
- When @xet7 or somebody else have reviewed and tested it, and @dwrencha has checked does it need to be turned off on Sandstorm, it becomes part of official version.
- Then @xet7 or somebody else will close the issue.

If you find that you don't have time to implement feature, please add details how far you got during implementation and add your work-in-progress code as pull request, and unassign yourself from issue.

There is no problem adding optional features that can be turned on and off in Settings.

## Do you accept donations or sponsors for features to motivate developers?

Yes, please come to our [Rocket.Chat][rocket_chat] to discuss details.

[rocket_chat]: https://chat.indie.host/channel/wekan
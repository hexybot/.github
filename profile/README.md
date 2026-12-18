# <img src="https://raw.githubusercontent.com/hexybot/.github/main/profile/avatar.png" width="84" height="84" alt=""> HexyBot

We build [HexyBot](https://github.com/hexybot/hexybot) for developers who want a second pair of eyes on a change, starting with the lines they just staged.

A useful review gives you a case you can test. Take this one-line change. JavaScript sorts the numbers as text, so 10 comes before 2. HexyBot can catch it locally, without a model key.

![Offline finding on scores.js line 1. The numeric-sort rule suggests passing a numeric comparator to sort 2 before 10.](https://raw.githubusercontent.com/hexybot/.github/main/profile/review-example.svg)

## Try it on your own code

[Build the CLI](https://github.com/hexybot/hexybot/blob/main/docs/review.md#build-once), stage a change in a trusted Git repository, then run these commands in the same shell.

```sh
node "$HEXYBOT" review --staged --dry-run
node "$HEXYBOT" analyze --staged
```

Both commands stay offline. For a model review, inspect the selected patch first and [choose a provider](https://github.com/hexybot/hexybot/blob/main/docs/review.md#pick-a-provider) approved for that code.

On GitHub, a maintainer can request an advisory review. A separate [draft workflow](https://github.com/hexybot/hexybot/blob/main/docs/drafts.md) can turn an approved issue into a patch and run the project's checks before opening a draft PR.

## Help improve a review

Found a missed bug or a false alarm? [Send a small synthetic example](https://github.com/hexybot/hexybot/issues/new?template=bug.yml) with the result you expected. Keep private code out of public issues. [Report vulnerabilities privately](https://github.com/hexybot/hexybot/security/advisories/new).

[Source](https://github.com/hexybot/hexybot) · [Guides](https://github.com/hexybot/hexybot/tree/main/docs) · [Roadmap](https://github.com/hexybot/hexybot/blob/main/ROADMAP.md) · [Contributing](https://github.com/hexybot/hexybot/blob/main/CONTRIBUTING.md)

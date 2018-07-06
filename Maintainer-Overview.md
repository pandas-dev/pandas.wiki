General overview of how to be a maintainer.

Make sure you're signed up for the mailing list https://mail.python.org/mailman/listinfo/pandas-dev.

## Issues

Feel free to tag. If it’s a bug / enhancement and seems reasonable mark as next major release. Regressions we can tag with current one. If it’s a duplicate (and do search as lots of new issues are); reference and tag as such (and close). Encourage PRs to fix from the reporter.

Feel free to look at older issues and look for duplicates, update tags etc.

## Pushing to Master

Don't.

## Pull Requests

Feel free to review anything, but pay particular attention to your "specialization" if you have one.
As much as possible, we have tools verify things (linting). Some things that aren't automatically reviewed

* New public methods are listed in api.rst
* Tests in the correct *location*
* Whatsnew for user-facing changes
* Reference to GH issue for regression tests

Use the Github tools to approve or request changes. You can request reviews from other maintainers if it's in their specialty. We are not in any real hurry to merge things and want to have multiple reviewers if possible.

In general, don't merge a PR if another maintainer has requested changes, unless it's obvious that the PR author has addressed the request.

## Helping in PRs

core folks can pull down and push to remote author branches - sometimes folks have a hard time updating - try to encourage / provide instructions - but sometimes it’s easier to simply pull down merge master and push back to fix their branches

if u need to fix something before a merge (typo / doc) then fix and push to the remote branch

all for working on stale PRs as well - generally just push to the original authors branch to get passing and such - we like to preserve original authorship (so you can create a new PR and close the original - but preserve the original commit, though squashing it is helpful)

## Merging PRs

Use the github button to squash and merge. The exception is backports, which are rebased and merged.
We generally remove most of the comments on the merge as sometimes these can be quite long and uninformative.

## Merging your own PRs

In general, don't. If it's minor then that's OK but only after notifying that you're merging soon (24 hours).

## CI

people often request jobs to be restarted - if u can sure, but generally this is almost a background process - so many times PRs will need many reviews so pushing again (and triggering ci) is totally fine

if CI breaks (maybe new version of a library or linting issue or whatever); these become a high priority to fix

## Specializing

so oftentimes on a new bug report you may not have expertise to tell if it’s a bug - feel free to ping others who might have knowledge (core or not) - there is a list of specialities i the wiki - though somewhat out of date

you can ping me if u r unsure who should have a look (of course u can ping multiple folks)

we have so many issues and PRs it’s really a matter of triaging a lot of the time

but certainly you can pick and choose what to work on 

## Milestones

Label & milestone blockers / regressions immediately when the issue or PR is opened.

Otherwise, wait until the PR is close to being ready.

## Backporting

We should be conservative with backports. They can introduce new regressions.

Performance improvements shouldn't be backported.

New features shouldn't be backported.
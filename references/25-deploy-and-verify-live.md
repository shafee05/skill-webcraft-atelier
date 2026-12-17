# Deploy and Verify Live

Copyright (c) 2026 Mohammad Shafee.

Deploying is a claim, verifying is the proof. A build that
passed locally and a commit that landed say nothing about what a
visitor sees; only the live site, opened and checked, does.

## Before deploy

- Deploy only with the owner's explicit go-ahead, after showing
  the preview or screenshots the change was judged on.
- Ship one known change at a time. Bundling five changes makes
  the broken one impossible to name and painful to undo.
- Note the version marker the live site will show: a version
  number, build stamp or changed line that proves the new build
  is the one answering.
- Confirm the basics ride along: page titles and share previews,
  privacy and terms where they belong, working contact paths,
  no placeholder text, no dead buttons, no invented numbers.
- Know the undo before the do: how the previous version comes
  back, and how long that takes.

## Deploy, then prove it

- After deploying, wait for the live version marker to change;
  poll it rather than assuming the host finished.
- Open the live pages as a visitor: home, the changed pages, one
  deep page, and the not-found page. Confirm the new content is
  actually there, not a cached older copy.
- Repeat the core journey live: main action, form submit, menu,
  search or checkout path as far as it can honestly go.
- Check the live site on a phone width too. Desktop-correct and
  phone-broken is broken.
- Confirm sharing works: paste the live link where it will be
  shared and see the real preview title and image.

## Report honestly

- Report live only after verification, with the URL, the version
  seen live, and what was checked.
- If part failed, say which part, what visitors see instead, and
  whether the old version still serves. Partial is not done.
- Never report from the build log alone. "Deployed" without a
  live check is a guess wearing a uniform.

## Failure handling

- Live site still shows the old version: check whether the
  deploy finished, whether the domain points at the new build,
  and whether a cache is serving stale pages. Name which one
  before redeploying blindly.
- New version live but broken: roll back first, diagnose second.
  Visitors should not wait inside your debugging session.
- Works on desktop, broken on phone live: treat as broken,
  fix, redeploy, and re-verify both widths.
- Sign-in or host access fails: stop, report the exact blocker,
  and never retry a rejected saved password.

## Verification gate

- [ ] Owner approved the exact change before deploy
- [ ] Live version marker confirmed changed on the real domain
- [ ] Changed pages, deep page and not-found page opened live
- [ ] Core journey and phone width checked on the live site
- [ ] Share preview seen working; rollback path known

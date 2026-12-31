<!-- Thanks! Please keep one topic per pull request. Security or privacy hole? Don't describe it here:
     report it privately first (repo Security tab > Report a vulnerability, see SECURITY.md). -->

## What changed

<!-- One or two sentences: what and why. Link the issue (Fixes #123) and any matching pull request in
     another EF Mesh repo (for example setup + app vectors + both apps). -->

## How I tested it

<!-- Maintainers re-run these locally before merging; CI is not the test runner.
     Paste the exact commands and the result lines (pass/fail counts). The repo's AGENTS.md lists them. -->

```
$ <command>
<result>
```

- [ ] I ran this repo's tests and they pass (or I explain below what fails and why)
- [ ] Nothing here needs a real radio, or I say what was tested on one (no transmissions on a live mesh)

## Privacy checklist

- [ ] Squad channels and private messages still never reach the server (uplink only on MediumFast,
      forest-chat, Weather)
- [ ] No position on a public channel finer than 19 bits
- [ ] No exact positions and no message text stored or logged
- [ ] Organiser counts still never under 5, and never say who
- [ ] No secret, password, real name, home path, private address or e-mail in the change (placeholders only)
- [ ] Does not apply: this change touches none of the above

## Screenshots (UI changes)

<!-- Before / after, both apps if the change is user-visible (the apps show the same screens and words).
     Large text and dark mode too if you changed a layout. -->

## Notes for the reviewer

<!-- Anything you are unsure about. If an AI tool helped, say so; you still own the change. -->

- [ ] My commits are signed off (`git commit -s`, Developer Certificate of Origin)

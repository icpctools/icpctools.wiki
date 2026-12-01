I've already opened up some issues, here are the rest of my notes which I'll turn into issues or PRs later:

ICPC Tools
- [ ] auto-contest pick didn't seem to work - but then we created multiple contests anyway
- [x] no app icons on Mac (#1421)
- [x] resolver still slow loading runs - was 4s on Mac but ~60s on Windows (#1428 improves this ~2x for many larger contests)
- [x] CDS view stripping of groups was incorrect (#1438)

Team view:
- [ ] should show a bigger countdown before the contest
- [ ] check privately signed certificates are ok, I had to use NODE_TLS_REJECT_UNAUTHORIZED=0
- [x] mobile: use short title, solved/penalty column could shrink to 3 letters (https://github.com/icpctools/team-view/pull/285)
- [x] document container use a bit more, e.g. the full command line (https://github.com/icpctools/team-view/pull/287)

Ideas for later:
- [ ] web-based balloon printer
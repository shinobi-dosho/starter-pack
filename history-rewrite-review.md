# Commit history rewrite review

The proposed replacement history converts the two Claude Opus 5 co-author
trailers on `cb8a89b` and `1ea50b4` to `Assisted-by: Claude Opus 5`.

The local comparison verified all 12 commit trees, author and committer
metadata, ordered parent links, and commit messages. Only the two trailer
lines changed. The rewrite changes every commit ID and drops 11 original
signatures. The three existing pull request descriptions contain no
attribution footers.

This draft is for review. Merging it would add this note and leave the
original commit history reachable from `main`. Replacing `main` would
require a separate, authorized force-push. Existing GitHub pull request
refs may retain the original commits.

## Commit map

```text
old                                      new
1ea50b4c746c1a723082543f5a217d263e861efd 652bd50cbd67dfc99ce193e07bd0b0fadbdd64a0
2f1c682a9c4d511d1e14bc5fdb42bc39026d2320 cf283ceebc77df238f25135ce604e0a790b35d2c
3034ad67afd1473fe95ca6ccc9b18304fa1ea67d a5db796b3d3e7bd1dafcf1886991b90cbe672a3c
4e8f9755118a0506b44d45528b32c3ca57ae1b35 bbb7e8bb2a5af62688cf0aa7b994c3bd18f64482
5211f50d85d70822f2fa3ca0da46d4e5ab0c6787 affded18a011e8d163deaa44627043e4ee523caf
573086d19c99e23c4626a8bc5e3d10fe742d691e e6186b59f694f81a8c48b31c22948cadd969bfb8
63a9d84d4e57d25149f891d1d1b53acf105edbea 682379e7c10216620d2afaeb180b1039745b2a56
93383a3e41d954bc1d9299ba9b0b4db22123ec10 edb738709536f01ce29389496fe0bffdc4a48ab3
9e61304e544dad379b37a4d0996cc4299282781a 4b654150747396be2a8de554e9b658f1b5892090
c960f3f115e209351fdb121a9365a36f0de1686c f881d2b42137ad6d53e98237ac6d6110328a6126
cb8a89b77997f471d63bf81b991fc324d6f6abbc 9b83f79100097dd321830b72b3c7e32a1475b99d
fd8faea121a92d4cea778dc5f14014663741c48a b7808fe853f7df822af8caed245585ca166a1b0f
```

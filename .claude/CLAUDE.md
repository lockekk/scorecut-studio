# Agent rules for this ScoreCut repo

Kept in `.claude/` so the published site never serves it.

- Commit times are free for this product. The global rule that moves commit
  timestamps out of 08:00-17:00 does not apply to ScoreCut repos (score-cut,
  scorecut-studio, scorecut-web and their clones): commit at the real time,
  without setting `GIT_AUTHOR_DATE` or `GIT_COMMITTER_DATE`. The noreply
  commit email (`lockekk@users.noreply.github.com`) still applies.
- Always implement with unit tests. Every code change (a feature, a behaviour
  change or a fix) comes with unit tests that cover it, added or updated in
  the same change, and run before the work is called done.
- Prove a bug with a unit test before fixing it: write a test that reproduces
  it and show it fails on the current code, fix the code, then run the test
  again to show it passes. Build tests from synthetic data, never from real
  user files. If no unit test can reach the code, say so and state how you
  checked it instead.

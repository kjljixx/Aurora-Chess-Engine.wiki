# Testing
This page is for some different test results regarding Aurora. All tests are conducted with an Intel i7-1260P.
## Time Control Scaling
This type of test tests how Aurora's strength scales with the time control it plays with.

Test with tc=10+0.1 and tc=5+0.5 conducted on September 18, 2023
```
Score of aurora10+0.1 vs aurora5+0.05: 2942 - 967 - 1091  [0.698] 5000
...      aurora10+0.1 playing White: 1545 - 435 - 521  [0.722] 2501
...      aurora10+0.1 playing Black: 1397 - 532 - 570  [0.673] 2499
...      White vs Black: 2077 - 1832 - 1091  [0.524] 5000
Elo difference: 145.1 +/- 9.0, LOS: 100.0 %, DrawRatio: 21.8 %
```

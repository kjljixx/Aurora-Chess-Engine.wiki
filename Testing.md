# Testing
This page is for some different test results regarding Aurora. All tests are conducted with an Intel i7-1260P.
## Playing Strength
This type of test tests how strong Aurora is compared to other engines.

Test with tc=120+1 (CCRL Blitz Time Control) against [Princhess v0.9.0](https://github.com/princesslana/princhess/releases/tag/0.9.0) ([~2271 CCRL Elo](https://www.computerchess.org.uk/ccrl/404/rating_list_all.html#:~:text=Princhess%200.9.0%2064%2Dbit)) conducted on January 26, 2024
```
Score of aurora vs princhess-v0.9.0: 692 - 573 - 335  [0.537] 1600
...      aurora playing White: 432 - 197 - 172  [0.647] 801
...      aurora playing Black: 260 - 376 - 163  [0.427] 799
...      White vs Black: 808 - 457 - 335  [0.610] 1600
Elo difference: 25.9 +/- 15.2, LOS: 100.0 %, DrawRatio: 20.9 %
```
This suggests that Aurora is approximately 2297 elo.

Test with tc=120+1 (CCRL Blitz Time Control) against [Shallow Blue v2.0.0](https://github.com/GunshipPenguin/shallow-blue/releases/tag/v2.0.0) ([~1719 CCRL Elo](https://ccrl.chessdom.com/ccrl/404/rating_list_all.html#:~:text=Shallow%20Blue%202.0.0%2064%2Dbit)) conducted on October 21, 2023
```
Score of shallowblue-v2.0.0 vs aurora: 599 - 658 - 143  [0.479] 1400
...      shallowblue-v2.0.0 playing White: 368 - 261 - 72  [0.576] 701
...      shallowblue-v2.0.0 playing Black: 231 - 397 - 71  [0.381] 699
...      White vs Black: 765 - 492 - 143  [0.598] 1400
Elo difference: -14.7 +/- 17.2, LOS: 4.8 %, DrawRatio: 10.2 %
```
This suggests that Aurora is approximately 1734 elo.
## Time Control Scaling
This type of test tests how Aurora's strength scales with the time control it plays with.

Test with tc=10+0.1 and tc=5+0.05 conducted on January 25, 2024
```
Score of aurora10+0.1 vs aurora5+0.05: 5981 - 1316 - 2703  [0.733] 10000
...      aurora10+0.1 playing White: 3340 - 471 - 1189  [0.787] 5000
...      aurora10+0.1 playing Black: 2641 - 845 - 1514  [0.680] 5000
...      White vs Black: 4185 - 3112 - 2703  [0.554] 10000
Elo difference: 175.7 +/- 6.2, LOS: 100.0 %, DrawRatio: 27.0 %
```

Test with tc=10+0.1 and tc=5+0.05 conducted on September 18, 2023
```
Score of aurora10+0.1 vs aurora5+0.05: 2942 - 967 - 1091  [0.698] 5000
...      aurora10+0.1 playing White: 1545 - 435 - 521  [0.722] 2501
...      aurora10+0.1 playing Black: 1397 - 532 - 570  [0.673] 2499
...      White vs Black: 2077 - 1832 - 1091  [0.524] 5000
Elo difference: 145.1 +/- 9.0, LOS: 100.0 %, DrawRatio: 21.8 %
```

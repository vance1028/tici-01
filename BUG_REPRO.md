# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

分级判定把该拆的包判成了能用的：GET /api/packs/pack-a5/grade 里 soh_per_10k 是 1200(12.00%),band 却是 [8000, 10001) 那一档,最后 grade 给的是 storage。帮我修掉。

分级表在 GET /api/bands 上,五档首尾相接:[0,2000) 报废、[2000,4000) 材料回收、[4000,6000) 低功率备电、[6000,8000) 梯次储能、[8000,10001) 整包车用。现在的表现：

1. pack-a5 读数 1200,落到了 [8000,10001) 那一档,最后判 storage(极差 500 把它从车用降了一档)；
2. pack-a4 读数 2800,也落到 [8000,10001),最后判 low_power;本该是 material；
3. pack-a2 读数 7200,也落到 [8000,10001),最后判 vehicle;本该是 storage；
4. 可是 pack-a1(8360)、pack-a3(8360)、pack-a6(8360)、pack-a7(5200) 四块全都是对的——所以不是「一直错」;
5. 我试了几个数:4000~5999 与 8000~10000 之间的读数都判得对,别的区间几乎都错,而且错的方向一致——都往最高那一档跑；
6. 读数 0 判出来是 vehicle;负数也是；
7. GET /api/carbon 的减排量跟着一起虚高,因为 reusable 翻了；
8. 降档规则本身是对的:极差超限会往下走,循环数超过 2500 不许上车,这些都还在；
9. 交接、电池护照、联单、一致性报告全都正常；
10. gofmt、go build 与 go vet 都一声不响,没有 panic 也没有报错。

复现:GET /api/packs/pack-a5/grade,看 verdict.band 与 verdict.grade。

期望行为：
- 交回来的那一档必须真的包含这个读数:floor ≤ 读数 < ceil；
- 恰好等于某一档 floor 的读数属于那一档;比它小 1 的读数属于下面那一档；
- 读数越高,档位不许往下走(单调)；
- 读数被限制在 [0, 10000]:负数按 0 算,超过 10000 按 10000 算；
- 七块内置包必须分别是 vehicle / storage / low_power / material / scrap / storage / low_power；
- 分级表本身(五档、首尾相接、交回副本)与降档、循环数这些既有行为不许变。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... -count=1 全绿。

## 含 Bug 版本

- 仓库：vance1028/tici-01
- 仓库地址：https://github.com/vance1028/tici-01.git
- parent SHA：0a6126a4ce7c20fdb4a468f2ceee2f1a7dfa7c55

## 复现步骤

```bash
git clone -- https://github.com/vance1028/tici-01.git bug-repro
cd bug-repro
git checkout --detach 0a6126a4ce7c20fdb4a468f2ceee2f1a7dfa7c55
go test ./internal/grade/ -run TestBand -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/grade/ -run TestBand -count=1 -v
=== RUN   TestBandContainsTheReadingItWasAskedAbout
    band_behavior_test.go:35: a reading of 0 came back as the band [8000, 10001) named "vehicle"
--- FAIL: TestBandContainsTheReadingItWasAskedAbout (0.00s)
=== RUN   TestBandAtEveryFloorIsThatBand
    band_behavior_test.go:45: a reading of exactly 0 came back as "vehicle", want "scrap"
--- FAIL: TestBandAtEveryFloorIsThatBand (0.00s)
=== RUN   TestBandJustBelowAFloorIsTheBandBelow
    band_behavior_test.go:57: a reading of 1999 came back as "vehicle", want "scrap" (the band below 2000)
--- FAIL: TestBandJustBelowAFloorIsTheBandBelow (0.00s)
=== RUN   TestBandRisesWithTheReading
    band_behavior_test.go:68: a reading of 4004 came back one band lower than the reading before it
--- FAIL: TestBandRisesWithTheReading (0.00s)
=== RUN   TestBandOfTheReadingsTheDatasetDocuments
    band_behavior_test.go:90: a reading of 7200 came back as "vehicle", want "storage"
--- FAIL: TestBandOfTheReadingsTheDatasetDocuments (0.00s)
=== RUN   TestBandClampsReadingsOutsideTheScale
    band_behavior_test.go:100: a reading of -1 came back as "vehicle", want "scrap"
--- FAIL: TestBandClampsReadingsOutsideTheScale (0.00s)
=== RUN   TestBandTableIsWellFormed
--- PASS: TestBandTableIsWellFormed (0.00s)
=== RUN   TestBandsHandsBackACopy
--- PASS: TestBandsHandsBackACopy (0.00s)
FAIL
FAIL	tici/internal/grade	0.005s
FAIL

```

stderr：

```text
warning: internal/grade/band_behavior_test.go has type 100755, expected 100644
warning: internal/grade/band_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/grade/ -run TestBand -count=1 -v
=== RUN   TestBandContainsTheReadingItWasAskedAbout
    band_behavior_test.go:35: a reading of 0 came back as the band [8000, 10001) named "vehicle"
--- FAIL: TestBandContainsTheReadingItWasAskedAbout (0.00s)
=== RUN   TestBandAtEveryFloorIsThatBand
    band_behavior_test.go:45: a reading of exactly 0 came back as "vehicle", want "scrap"
--- FAIL: TestBandAtEveryFloorIsThatBand (0.00s)
=== RUN   TestBandJustBelowAFloorIsTheBandBelow
    band_behavior_test.go:57: a reading of 1999 came back as "vehicle", want "scrap" (the band below 2000)
--- FAIL: TestBandJustBelowAFloorIsTheBandBelow (0.00s)
=== RUN   TestBandRisesWithTheReading
    band_behavior_test.go:68: a reading of 4004 came back one band lower than the reading before it
--- FAIL: TestBandRisesWithTheReading (0.00s)
=== RUN   TestBandOfTheReadingsTheDatasetDocuments
    band_behavior_test.go:90: a reading of 7200 came back as "vehicle", want "storage"
--- FAIL: TestBandOfTheReadingsTheDatasetDocuments (0.00s)
=== RUN   TestBandClampsReadingsOutsideTheScale
    band_behavior_test.go:100: a reading of -1 came back as "vehicle", want "scrap"
--- FAIL: TestBandClampsReadingsOutsideTheScale (0.00s)
=== RUN   TestBandTableIsWellFormed
--- PASS: TestBandTableIsWellFormed (0.00s)
=== RUN   TestBandsHandsBackACopy
--- PASS: TestBandsHandsBackACopy (0.00s)
FAIL
FAIL	tici/internal/grade	0.091s
FAIL

```

stderr：

```text
warning: internal/grade/band_behavior_test.go has type 100755, expected 100644
warning: internal/grade/band_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/grade/ -run TestBand -count=1 -v
2. 全量回归通过：go test -timeout=120s ./... -count=1
3. gofmt -l . 无输出，go build ./... 与 go vet ./... 均通过
4. 仓库自带 Dockerfile 的 docker build --target verify 通过，--target runtime 仍可构建，容器起来后 GET /healthz 为 200 且 GET /api/packs/pack-a5/grade 的 grade 为 scrap
5. 断言的是公开行为：交回的档位真的包含读数、每一档 floor 属于自己、floor-1 属于下面一档、档位随读数单调不降、越界读数被限制、七块内置包的判定
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「在结果外面补一层校正」绕过：同包用例直接对 grade.Of 断言，并且要在整个 [0, 10000] 上逐点扫过
8. 不得把表改成逐档线性扫描之后就不管了——线性扫描是可以接受的修法，但同包用例同时要求表保持五档首尾相接、Bands() 仍交回副本，并且 grade.Judge 的降档与循环数规则一个字不变

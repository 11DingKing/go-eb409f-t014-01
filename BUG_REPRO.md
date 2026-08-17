# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

接口把业务冲突当成参数错误返回，请帮我修复。

go test ./... 里这条一直是红的：

  --- FAIL: TestAPI_HighRiskSignFlow (0.01s)
      handlers_test.go:104: start without signature: expected 409, got 400

现场对应的是：高风险工单（涉及电池模组更换）还没完成调度中心与厂家工程师双人签字，直接调 POST /api/orders/{id}/start，接口返回 400 Bad Request。前端按参数错误提示“请求格式不正确”，班组长以为自己字段填错了，实际是缺双人签字这个业务前置条件。温度报警超过十分钟才调 POST /api/orders/{id}/grade 定级，也同样返回 400。

对比：状态本身不允许的迁移（比如待派发状态直接开工）返回的是 409 Conflict，实体不存在返回 404，这两类都是对的。

期望：业务前置条件不满足这一类拒绝要按状态冲突返回 409（与不合法迁移一致），错误信息内容保持原样。修复后请保证 go test ./... 全绿，不要修改或跳过测试。

## 含 Bug 版本

- 仓库：11DingKing/go-eb409f-t014-01
- 仓库地址：https://github.com/11DingKing/go-eb409f-t014-01.git
- parent SHA：b56b69cb1494c963b6221153413ff8542b7d4466

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/go-eb409f-t014-01.git bug-repro
cd bug-repro
git checkout --detach b56b69cb1494c963b6221153413ff8542b7d4466
go test ./... -run "^TestAPI_HighRiskSignFlow$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./... -run "^TestAPI_HighRiskSignFlow$" -count=1 -v
?   	energyops/cmd/server	[no test files]
?   	energyops/internal/config	[no test files]
?   	energyops/internal/domain	[no test files]
=== RUN   TestAPI_HighRiskSignFlow
    handlers_test.go:104: start without signature: expected 409, got 400
--- FAIL: TestAPI_HighRiskSignFlow (0.05s)
FAIL
FAIL	energyops/internal/httpapi	0.142s
testing: warning: no tests to run
PASS
ok  	energyops/internal/scheduler	0.042s [no tests to run]
testing: warning: no tests to run
PASS
ok  	energyops/internal/service	0.054s [no tests to run]
testing: warning: no tests to run
PASS
ok  	energyops/internal/state	0.045s [no tests to run]
testing: warning: no tests to run
PASS
ok  	energyops/internal/store	0.046s [no tests to run]
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./... -run "^TestAPI_HighRiskSignFlow$" -count=1 -v
?   	energyops/cmd/server	[no test files]
?   	energyops/internal/config	[no test files]
?   	energyops/internal/domain	[no test files]
=== RUN   TestAPI_HighRiskSignFlow
    handlers_test.go:104: start without signature: expected 409, got 400
--- FAIL: TestAPI_HighRiskSignFlow (0.00s)
FAIL
FAIL	energyops/internal/httpapi	0.007s
testing: warning: no tests to run
PASS
ok  	energyops/internal/scheduler	0.002s [no tests to run]
testing: warning: no tests to run
PASS
ok  	energyops/internal/service	0.002s [no tests to run]
testing: warning: no tests to run
PASS
ok  	energyops/internal/state	0.002s [no tests to run]
testing: warning: no tests to run
PASS
ok  	energyops/internal/store	0.002s [no tests to run]
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试通过：go test ./... -run '^TestAPI_HighRiskSignFlow$' -count=1 -v
全量回归 go test -timeout=120s -count=1 ./... 通过，go build ./... 与 go vet ./... 通过
守卫拒绝（未双签开工、超时定级）返回 409；不合法状态迁移仍为 409；未找到实体仍为 404；请求体解析失败仍为 400；不得修改或跳过既有测试

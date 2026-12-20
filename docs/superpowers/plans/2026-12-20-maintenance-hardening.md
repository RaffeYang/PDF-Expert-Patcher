# v1.4.4 实施计划

用户已授权在当前项目落实；保留已有 README 修改，不提交或部署。

- [x] tests/test_deploy.py：安装临时替身后构造重复路径，验证 check 失败且不写文件；包括单 slice 和仅第二 slice 重复。
- [x] tests/TestHost.m：增加禁用与标量 ivar 模式，验证约束未改且原 layout 被调用；旧库应失败。
- [x] tools/deploy.py：将检查改为 count == 1，输出重复注入诊断。
- [x] src/TabPatch.m：检查 ivar 类型编码；禁用时跳过 FixConstraints 并保留原 layout。
- [x] tools/test.sh：纳入上述模式及值为 0 的禁用测试。
- [x] VERSION、CHANGELOG、README、docs：更新为 1.4.4，明确未部署与验收范围。
- [x] 使用独立临时构建目录执行 ./patch.sh --test，检查 diff 和真实安装状态；不覆盖项目 build 或真实模块。

完成证据：39 项 Python 测试与完整临时部署回归通过；真实安装沙盒外只读检查通过，四模块哈希未变。

# 能力生命周期本地交付验收 — 2026-10-09

本轮授权：直接实施，保持整个 `/Users/bytedance/privatecode` 开放，研究并改善管理后台。已安装本地 0.2.0；后台 http://127.0.0.1:8776。没有推送、公开发布或付费。

## 架构决定与实际结果

全局规则负责阶段收尾的固化判断；privatecode-default 负责按原 cwd 和任务发现；skill-evolution-loop 负责最小 canonical owner 及 existing/script/skill/no_change/HOLD 分流；Creator 提供流程包；Observatory 保存不可变来源/版本/调用账本。原 hooks 仅采集，定义及信任没有改变。这样既能跨项目调用，又不会把判断、重放或外部副作用塞进每次 Stop。

| 原问题 | 已实施 | 可观察验收 |
|---|---|---|
| 成功流程缺少固定入口 | 成功收据→分流→冻结包→正反例→启用→回放 | 实际新命令六个正反例通过，在 bybit cwd 新 CLI 进程回放，根独立检查产物 |
| 创建背景与来源丢失 | 目的、背景、project/session/turn/scenario、创建证据、birth 与 first_seen 分离 | 真实目录与固化抽屉可见；老来源保持 UNKNOWN |
| 重复观察虚增次数 | logical invocation 去重；channel/attempt 和各阶段分别保留 | 多渠道与重复投递回归通过；bybit 一次调用有两个渠道，执行/验收均为1 |
| 版本漂移与复制维护 | immutable snapshot、canonical ID、同 owner 更新、停用保留历史 | 版本、身份迁移、作用域与 drift 拒绝检查通过 |
| 后台难以追溯 | 工作台、能力目录、流程固化、复用记录；相关筛选、分页、证据和关联跳转 | 实际 API/浏览器的列表→详情→关联调用、分页与刷新通过 |
| 交互细节 | 中英、草稿恢复、断线状态保留、Esc、inert、双向焦点循环、窄屏列表/导航 | 真实浏览器复验；390px 页面无横向溢出 |

研究与采用/不采用决定见 [CAPABILITY_LIFECYCLE.md](CAPABILITY_LIFECYCLE.md)。参考 Laminar/Langfuse 的对象与追踪路径、shadcn 表格和 Radix 焦点合同，继续使用本地 React/lucide 组件；保留此前接受的白/青视觉方向。原体验研究/方案文件未覆盖。

## 验证与运行证据

- 后端完整52项通过；后续修改的事件去重13项与发现投影3项复验通过。
- 前端2项真实隔离 HTTP API 集成检查通过，包含筛选、语言、刷新、草稿和抽屉焦点循环。
- npm构建、compileall、实际diff检查、0.2.0 wheel/sdist的源码及字节核验通过。私有账本、来源会话和收据没有打入分发包。
- 实际8776服务重启；安装版本0.2.0；API scope精确为整个privatecode；HTTP JS/CSS字节与最终包一致。8796隔离测试服务已停止。
- 72项能力、2条固化记录：71个现有 canonical Skill 元数据及一个新命令；一条固化选择复用既有skill-evolution-loop。未为各项目复制基础实现。
- Impeccable检测的三条旧提示框粗边已修复；真实浏览器无console warning/error。

私有原始证据位于 `.local/upgrades/20261009-capability-lifecycle/`，包括 full-tests-final.txt、redelivery-tests.txt、discovery-tests.txt、web-tests-final.txt、distribution-verification-final.json、activation-readback-final.json、创建/回放/验收收据及最终截图。

## 证据边界与维护

一次执行/验收属于 activation_canary，不是自然任务业务收益。已有能力的历史出生与未跟踪使用未知；读取/提及不证明遵循，验收关联不证明因果收益。当前转录适配只支持已核对版本；更高版本留HOLD。判断型Skill的结构检查不能单独启用，需独立向前执行证据；已有性能晋升轨道的签名/领域/成本门保持原合同。纯JSON命令使用隔离解释器与受限运行环境，这不是执行不可信代码的安全沙箱。

后台已验工程和浏览器路径，代表性人类可用性、自然任务重复复用、token/耗时节省和业务效果仍 UNKNOWN。当前taxonomy在开工前已有inventory drift；本轮不认证其他会话的并发Skill改动。两个external worker未交可验实现，根已接管、关闭worker并释放lease，不宣称委派提速。

全局改动前后对照和哈希、源码备份、state-before.sqlite3及原owner安装/回滚收据保存在上述私有目录。后续修复走同一个owner；安装内容漂移先回读，未知副作用不自动重试。

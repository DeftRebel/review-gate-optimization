# 审查脚本（审查门禁）优化说明：已完成项、开发流程与待评估问题

快照时间：2027-01-01 12:38（北京时间）。B 批当时已构建、独立审查进行中，
不计入“已完成”；C/D 批未开工。本文供其他 AI 评估“还能否进一步优化”，
请先看第 7 节硬约束，再给建议；凡建议削减覆盖面、抽查代替全量、跳过
当通过的，直接视为不合格方案。

## 0. 背景：为什么做这套门禁

场景：Android 输入法 APK 改包（小布输入法引擎/词库 + Gboard 布局，
手写 smali 补丁），每版在官方包上套改，真机验收。2027-01-01 凌晨
连续两起事故暴露流程问题：

- v68：换底包后混淆名改名（head/r0 改名 s0，旧名被合成 lambda 复用），
  新增类 GbEmojiBar 残留旧字段引用，真机点 ?123 抛 NoSuchFieldError
  崩溃重启。根因：成员描述符审计漏了新增类，独立审查只抽查 10 个
  文件就报了通过。
- v68c：手写 smali 新方法空路径无 return，顺序落入 catch handler 的
  move-exception，ART 拒整类，键盘+设置全崩，连崩溃日志类自己都崩，
  什么都没记下。构建者与审查者通读都漏了这个模式。

结论：可脚本化的检查必须全量执行、报覆盖分母、结果可独立复现；
抽查只能标“部分核实”，不得放行。门禁脚本的作用是加速验证与独立
审查流程，不降严谨性；它不替代审查者判断，也不能自己给出 PASS。

## 1. 系统构成（两层）

### 1.1 通用层 review-gate（tools/review-gate/）

- `review_gate.py`（约 2100 行）：prepare / finalize / status 三命令。
  - prepare：冻结审查对象（include 文件清单+哈希）、复跑 required
    验证命令、生成证据包（EVIDENCE.md、evidence.json、逐命令日志、
    findings.json、review 模板）。prepare 永远只产出 NEEDS_REVIEW
    或 VERIFICATION_FAILED，没有审查报告就是不通过。
  - 独立审查者用原配置独立 re-prepare 到新目录，比对 bundle 指纹与
    命令结果，再填 review.json。reviewer_id 必须不同于 builder_id，
    独立性声明 fail-closed（reviewer_kind、reviewer_session_id 不得
    与构建者相同、independent_context=true，缺一 FAIL）。
  - 六类审查（逻辑、隐藏边界、潜在崩溃、资源泄漏、并发、兼容性）
    逐项必须有 status+evidence；issue_found 必须有 finding；open 的
    critical/high、或以 wontfix/accepted_risk 放行的 critical/high
    一律拦截；fixed 必须写 fix+retest，critical/high 标 fixed 还须
    carried_from 上一包指纹（真修复必然改文件、原包指纹失效，须
    重新 prepare 在新包审查）。
  - finalize PASS 签发 receipt.json：HMAC-SHA256 绑定 bundle 指纹与
    evidence/review/final 哈希，并与账本 .review-gate-receipts.jsonl
    哈希链衔接；status 每次复核指纹+收据，PASS 后文件再变报 STALE。
  - 配置必须写 coverage_notes（覆盖了什么）与 blind_spots（没覆盖
    什么），空着拦截；include 零匹配或被 exclude 全丢弃，prepare
    直接报配置不完整。
  - 证据包文本做密钥脱敏（模式匹配，有界；冷门形式可能漏，证据包
    不外发）。同包文件锁防并发 prepare/finalize（POSIX flock）。
- `audit_smali_descriptors.py`（约 315 行）：全量成员描述符审计，
  见 2.2。
- 黑盒测试 tests/（test_review_gate.py + test_audit_descriptors.py）。

威胁模型（明示边界）：防流程偷懒、自欺、审查对象被悄悄替换；
不防故意伪造（本地文件+持有 HMAC 密钥者理论上能伪造收据，reviewer
身份是荣誉制）。收据价值是篡改留痕；审查者仍必须独立 re-prepare
比对指纹，不能只读构建者给的包。

### 1.2 特化层 xiaobu_gate（ime-gboard-mod/work/）

- `xiaobu_gate.py`（约 920 行）：按版本生成门禁配置（changed 清单、
  双树清单、release manifest、timing 汇总、汇报卡派生）。
- `xiaobu_checks.py`（约 2850 行）：领域检查子命令 + gate-run wrapper。
- `verify_exact.py`：smali 精确类型检查（寄存器汇合点 int/object
  冲突等），范围由 changed.json 驱动。
- 黑盒测试 work/tests/test_xiaobu_gate.py。

### 1.3 检查清单（16 项 required，全部失败拦截，各报分母）

便宜档（恒跑）：resid 资源 ID、handler 落入扫描（改动集全部方法）、
manifest 组件存在性、identity 身份签名（包名/版本/zipalign/v3 签名/
证书哈希/权限与 exported 集 diff）、dex 逐个完整性（magic/adler/
header 计数）、apktree 成品-源树一致、reflect 反射残留旧名、access
访问权限/invoke 一致性、entrydiff APK 条目 diff、changeset 改动集
对账（含同 inode 硬链接写穿）、verify-gb 寄存器粗类型（差分包装扣
官版存量误报+基线）、dupclass 重复类/类总数。
贵档：verify-exact 精确类型、descriptor-audit 全量成员审计
（含新增类，报 files/refs_checked/external_skipped/new_unresolved，
带官版基线只拦新增未解析）、reproduce 补丁复现（bwrap 沙箱隔离
重跑 patch，产物树与交付树逐文件 diff；AST 写路径白名单判定，
降级默认拦截）。
末项 timing-summary 汇总逐项计时。

已知盲区（写进配置 blind_spots，审查者须表态）：反射动态拼接查不全；
reproduce 网络未隔离（--unshare-net 在本 VM loopback 失败；pid 隔离
后 patch 无宿主文件写能力）；AST 动态构造写路径靠 bwrap 兜底；
apktree 不查指令级字节码；描述符审计外部 owner 跳过；几何/手感/
云联想须真机；离线语音不验。

## 2. 已完成的优化（按时间，均经独立审查 approve）

### 2.0 门禁本体建成

通用层经八轮独立审查、特化层经五轮独立审查才 approve 交付。
审查轮次抓到的典型洞：verify_gb 打印 ERRORS 却恒 exit 0（只看退出码
会误判通过，门禁加输出拦截）；双树同大小改动+freeze 改指针；
bwrap 缺 pid 隔离可经 /proc 写穿（加全套 unshare）；res/dexopt 条目
默认放行过宽；reflect 无清单静默跳过。每一轮 request_changes 都
修复+加回归探针+复审，不带病放行。

### 2.1 P0 去重优化（失败循环提速，成功路径不提速）

四件，通用核心未动，只改特化层：

1. 逐项计时：全部命令经 gate-run wrapper，逐项计时 jsonl 落盘；
   timing-summary 汇总逐项表+总墙钟入证据包；prepare 后写
   gate-vXX-timing.json。优化前成功样本逐项：audit 约 99-104s、
   reproduce 50-79s（历史最高 303s）、verify-exact 约 23s、其余
   12 项合计约 32s。
2. verify/audit 参数化：verify_exact 通用化，CHANGED 从
   gate-vXX-changed.json 自动取，不再每版复制变体文件；成员审计
   只保留一份全量版，构建者侧补丁行审计变体不再新建（prepare
   即验证）。灵敏度探针：通用版对 v68 树精确报 GbEmojiBar 参数
   s0 不可赋给 r0。
3. release manifest：prepare 生成并入冻结（版本、prev、底包/产物
   哈希、changed 三清单、期望分母、检查集含 tier、残留清单、
   白名单、真机验收清单）；汇报卡由 manifest+证据包+timing 派生，
   单一派生源，消除多处手工记录漂移。
4. fail-fast 排序：按实测墙钟便宜在前重排；贵档（verify-exact/
   audit/reproduce）在已有任一失败时跳过，打印 SKIPPED-FAILFAST
   并 exit 1——跳过=失败，状态必 VERIFICATION_FAILED，不能用
   fail-fast 的包 approve，修复后必须全量重跑。便宜档恒跑保
   证据完整。

实测（同树）：成功路径 prepare 约 242-252s，未变快（四件都不减少
成功路径工作量，如实记录）；失败路径 v68 约 460s→64s、v68c
约 231s→36s。增量重跑缓存本轮只做了设计（输入集哈希缓存+等价
证明方案），未启用，理由见第 7 节。

### 2.2 成员审计热点修复 + 分片并行（最大的一刀）

先只读测量再动手：审计约 105s 中 scan（IO+正则解析）占 99%、
resolve 仅 1s，CPU 利用率约 80%。分片实验（原型放 /tmp，不改
本体）发现真凶不是正则：scan_tree 对每条 ref（998k 条）都调
str(path.relative_to(root))，约占 70s。

集成方案（用户确认“先修 relative_to，再上 w2 并行”）：

- 每文件预计算相对路径一次：单进程 106.6s→31.5-37.1s。
- --jobs 默认 2 分片并行：连续 chunk 保序合并，resolve 串行不变；
  审计降至约 15-20s。w3/w4 无收益（有效 CPU 配额约 2 核，
  nproc=4），硬上限 MAX_JOBS=4。
- 内存钳制：预算 400MB 基数+125MB/worker，jobs=2 需
  MemAvailable≥650MB（峰值上界约 702MB），不足降档串行并在
  日志明示，绝不静默；读不到内存钳到 2。本机 prepare 中段
  MemAvailable 常只有 200-650MB，降档串行（约 32-35s）是常态。
- worker 失败判失败不跳过：首版 Pool.imap 在 worker 被 SIGKILL
  时无限挂起（独立审查探针抓到，OOM 是现实路径），改
  ProcessPoolExecutor.map，进程级死亡抛 BrokenProcessPool、
  明示 worker died、exit 3。审查者自建五种 worker 死亡形态
  （全杀/首 chunk 自杀+慢跑/os._exit/SIGSEGV/外部 SIGKILL）
  全部 0.1-2s 内 exit 3、无残留。
- 合并对账：chunk 数/文件读数/refs 总数对账（口径诚实降级：
  只能抓合并 bug 与漏读，抓不到 chunk 内丢 refs，通读确认无
  此路径）；基线生成查 returncode，审计失败不写空基线缓存。
- 测试层教训：worker 自杀探针测试没 mock 内存，低内存降档串行
  时 killer 在主进程把测试自己杀了（构建者 44/44 只在内存充足
  时成立且未披露条件，复审亲跑 43/44 抓到）。修复：测试强制
  actual=2 并断言日志证明真并行，低内存（225-333MB）验收全过。

等价证明（全量，非抽查）：v69 jobs=1/2 计数全同
（files/classes=24109、refs_total=998452、checked=679734、
external=318718、unresolved=26、new=0），classes 全量哈希与
refs 有序哈希逐字一致；v68 并行版仍拦截 new_unresolved=7，
6 条指名 GbEmojiBar 的 head/r0 字段 a/c/d。prepare 成功路径
约 252s→157s（内存充足轮）/约 173s（低内存降档轮）。
共享索引方案评估后放弃优先权：天花板仅省 15-25s，并行先行。

### 2.3 A 批：结构化 findings + 超时心跳 + reproduce 四段计时

1. 结构化 JSON findings：检查输出 FINDING_JSON 行（check/kind/
   severity/file/location/expected/actual/message），门禁收集入
   证据包 findings.json，人读日志保留。findings 哈希记入
   evidence 并绑定收据，单文件篡改/删除/换包即 FAIL/STALE；
   critical/high 即使 exit 0 也判失败；畸形行 fail-closed；
   无结构化 finding 的失败命令合成指名 finding（SKIPPED-FAILFAST/
   超时各有 kind）；无失败明示 empty=true。指名覆盖审计、
   verify-exact、handler、reflect、reproduce、跳过、超时等路径。
   目的：失败指名机器可读，修一轮少读一轮日志。
   首审抓到 3 个 high 洗白洞并修复：截断吞 critical（1000 条
   medium 挤掉 critical，改 blocking 优先保留+全量计数）、
   输出超 10MB 上限吞 critical（超限判失败）、stdout/stderr
   拼接吞 finding（分流解析）；另 5 个 medium（超时杀不净
   setsid 逃逸、status 不报终态篡改、SIGTERM 清理不执行、
   patch 输出注入伪造 finding、exit0+high 不 fail-fast）。
   复审自建约 89 场景探针全拦截后 approve。
2. 超时心跳：长检查每 30s 一行心跳（检查名/已跑/超时上限），
   不刷屏；超时杀进程组+快照后代（含 setsid 逃逸）判失败
   明示，超时不是跳过，后续检查照常跑。
3. reproduce 四段计时：copy/patch/diff/cleanup 逐段入证据包；
   预算按引用树分档 300s/树（单树实测 50-93s、三树
   257-303s），外层超时=预算+180s；降级/超时/清理失败路径
   同样落盘。

A 批验证：黑盒 review-gate 59/59、xiaobu_gate 49/49（审查者
亲跑一致）；v68 拦截守恒且 findings 指名 GbEmojiBar
（head/v0.smali:656）；v69 16/16、findings 为空。
新数据：reproduce 四段波动极大，diff 一段三轮 7.5s/42.5s/63.7s，
copy 15-27s，patch 约 2s，cleanup 约 2-3s；prepare 墙钟
96.9-198.8s，波动主要来自 diff 的 IO/缓存，未定位根因，
如实记录不宣称提速。A 批本身开销（写 JSON+心跳）可忽略。

## 3. 开发流程（严格开发模式，每批照此执行）

用户定版的严格模式，写代码一律走完五阶段，无小修例外：

1. 分析：读相关代码、理解架构与调用关系、找涉及文件、分析对
   现有功能的影响。不改任何文件。
2. 方案：给出具体实现、改哪些文件及原因、潜在风险；需求有
   歧义先问用户。得到确认后再实施。
3. 实施：最小改动原则；不改无关文件、不擅自改架构、不用模拟
   实现代替真实功能、不删测试解决失败、不静默吞错误。
4. 验证：实测（真跑脚本/接口，以真实返回为准）；检查异常与
   边界；回放守恒（见下）；禁止虚构测试结果，未跑的明说。
5. 独立审查（交付前必备关卡，与验证缺一不可）：另派审查者，
   假设实现由其他开发者提交、构建者声称可能有误，探针亲跑
   优先；查逻辑错误、隐藏边界、潜在崩溃、资源泄漏、并发、
   兼容性。构建者自查不等于独立审查，未审查产物只能标
   “未审查”，不得宣布完成、不得交付。request_changes 就
   修复轮+复审循环，直到 approve 或确证卡死。
6. 总结与复盘：汇报改动文件、实现、测试结果（分母齐全）、
   残余风险；复盘按归档范围落文件（跨项目规则进 AGENTS.md，
   项目细节进项目文档，一次性问题只进当次总结）。

组织方式：统筹者派构建者与独立审查者，自己不写生产代码；
构建、审查、修复、复审是不同子任务/上下文。审查者只读本体
（可写审查报告），禁止改代码、禁止 finalize。

审查等价保证（2027-01-01 修订，关键）：可脚本化检查必须全量
执行且结果可独立复现，禁止抽查代替；两种等价复现任一成立即可
——审查者亲跑全量，或门禁脚本哈希冻结+输入指纹绑定+审查者
独立 reproduce。等价性须证明、不得假设。每项检查报覆盖范围
与分母（查了多少/总共多少、排除了什么及理由），覆盖不全即
结论降级为部分核实、不得放行。构建者声称的审计数字审查者
须独立复现，复现不了的不计入通过依据。规则是手段不是目的：
等价保证成立即可改表述或换实现，但没有证明就砍规则等于
抽查放行。

回放守恒（每批验收口径）：已知坏样本 v68 必须
VERIFICATION_FAILED 且指名 GbEmojiBar；v68c handler 扫描恰
命中 GbCrash 两方法；好样本 v68b/v69 必须 NEEDS_REVIEW
16 项全过。改门禁脚本会使旧证据包指纹失效，旧 PASS 作废，
须重 prepare+重 finalize（计划全部批次做完统一重 finalize
一次，不逐批重跑）。

## 4. 当前耗时画像（成功路径，单树样本 v69）

- prepare 墙钟：约 97-199s，波动大头是 reproduce diff 的 IO。
- reproduce：26-86s（copy 15-27s 真复制、patch 约 2s、
  diff 7.5-63.7s、cleanup 2-3s）。
- 成员审计：16.5s（w2）至 32-35s（低内存降档串行）。
- verify-exact：约 19-24s。
- 其余 12 项便宜检查合计约 32s。
- 黑盒测试全量：review-gate 59 例约 27s + xiaobu_gate 49 例
  约 28s（A 批口径；B 批构建后 63+56 例约 71s，未审查）。
- 环境：有效 CPU 约 2 核；MemAvailable 常 200-650MB；
  IO/缓存波动显著，同一脚本同一包 diff 可差 8 倍。
- 失败路径：便宜项先失败时约 36-64s 出结论（贵项跳过）。

## 5. 进行中（未完成，不计入已完成）

B 批（构建完成、独立审查进行中，标未审查）：

- 变异探针套件：12 探针，每探针对照组（未变异应通过）+变异组，
  走最小 prepare，判定读 findings.json，断言预期检查以预期
  理由拦截（只失败但理由错位判探针 FAIL）。覆盖 descriptor
  改名、verify-exact 类型、handler 落入、dex 头全零、清单外
  篡改、更新残留、重复条目、签名篡改、private 跨类、resid
  未解析、manifest 缺失、reproduce 不一致。构建者实测 12/12
  共 10.3s；顺带抓到 identity 真 bug（aapt2 失败原为
  traceback，现判 FAIL 指名）。
- 验收一键化：一条命令跑环境预检（工具链、bwrap 功能探针、
  内存、磁盘、脚本哈希；一轮只跑一次不读旧缓存）+黑盒全量
  +变异探针+回放守恒，人读摘要+JSON；默认档回放读现有证据包
  并校验时效（脚本哈希新鲜才算证据，过期 FAIL），--full 真跑
  prepare，--quick 跳过项总体 INCOMPLETE 不算通过。构建者实测
  默认档 PASS 约 86s。
- A 批 5 个残余 Low 修复（evidence 汇总交叉核对、reproduce
  极大预算、gate-run 信号转发、double-fork 逃逸 subreaper、
  U+2028 转义）。

## 6. 已规划未做（C/D 批）

- C 批：解包缓存/晚签名 + 哈希轮内合并。原设想硬链接克隆
  省 reproduce 真复制（11-25s），但 A 批数据表明 diff
  （7.5-63.7s）比 copy 更贵且波动更大，靶子可能要改瞄 diff。
  硬链接克隆必须先断链防写穿（原地改文件会写穿缓存）。
  哈希只做轮内合并，跨阶段复算是冻结校验本身，保留。
- D 批：增量索引/缓存，默认关，先影子模式与全量逐项比对，
  连续多版一致再谈默认开。输入集声明不全会导致旧结果冒充
  新证据（与覆盖面造假同类），是最高风险项，故排最后。

## 7. 硬约束（评估优化建议时不可违反）

1. 可脚本化检查全量执行、报分母；抽查只能标部分核实。
2. 跳过/超时/降级不等于通过：fail-fast 跳过=失败且该包不可
   approve；超时判失败；降级默认拦截，显式放行须明示记录。
3. 跨阶段哈希复算保留（冻结校验本身）；findings/证据单文件
   篡改必须可检出。
4. 缓存/增量结果不得冒充本轮证据：启用前须影子模式等价证明
   （随机改动后增量与全量逐项比对一致）；验收预检不跨轮缓存。
5. 构建者与审查者分离；未审查不得交付；审查结论 request_changes
   必须修复+复审循环。
6. 计时结论只认同树实测，禁止估算冒充；波动如实记录，不把
   IO 波动归因于某次改动，也不宣称未证实的提速。
7. 等价性须证明：并行/缓存/合并类改动须给出全量等价证据
   （计数、哈希、明细逐项一致），坏样本拦截守恒。
8. 环境现实：有效 CPU 约 2 核，内存常不足 650MB，IO 波动大；
   方案须在低内存下明示降档而非静默或误报。

## 8. 请其他 AI 重点评估的问题

1. reproduce diff 波动（7.5-63.7s）根因与优化：当前是沙箱真复制
   后重跑 patch 再逐文件 diff。哈希树比对、reflink/CoW、
   只 diff 改动集+清单对账等方案，哪些不削弱“复现产物与交付
   树一致”的证明强度？需要先测什么数据？
2. 贵档三项（verify-exact 约 20s、审计 16-35s、reproduce
   26-86s）能否并行跑？CPU 约 2 核、IO 争抢下实测收益如何
   设计实验？fail-fast 语义与并行如何共存？
3. 成员审计进一步优化：正则解析 24k 文件/998k refs，索引
   结构、增量解析、解析器替换的收益上限与等价证明成本？
4. verify-exact 约 20s 的内部热点未知，值得先做阶段分解吗？
5. 黑盒测试全量约 55-71s：并行跑测试、探针与黑盒去重的
   安全边界在哪？哪些测试是审查洗白洞的回归锁不能动？
6. 流程开销：每批构建+首审+修复+复审多轮、改脚本即指纹失效
   须重 prepare/finalize。等价保证框架下，哪些轮次可合并、
   哪些证据可复用而不降保证强度？
7. C/D 批排序是否合理：diff 优化、解包缓存、哈希合并、
   增量索引，哪个先做收益/风险比最高？影子模式等价证明
   设计是否足够？
8. 还有哪些洗白洞/覆盖盲区没堵：findings 截断、输出上限、
   注入伪造、进程逃逸、协调篡改（finalize 前改 findings+
   evidence 哈希）等已知残余之外，审查者视角还能构造什么
   绕过路径？

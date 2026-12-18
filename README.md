# 拓扑中的选择与覆盖 / Six problems from Open Problems in Topology II

六道题的七个 Lean 入口覆盖连续选择、函数空间和开覆盖。第 388 与 389 题形成对照。对无限 Hausdorff 空间，非空闭集族上的连续选择一般不能保证存在较弱的线序拓扑并使每个非空闭集有最小元。加入序列紧性后，结论成立。第 478 题保留集合论前提。

**Lean 4.36.0 · Goldbach CI 已验收 / Accepted.** 已逐文件核对 7 个证明文件的 SHA-256。下表链接到原始回执。[独立构建记录 / Verification runs](https://github.com/OurGoldbachProofs/topology-selection-and-covering/actions/workflows/verify.yml)

Seven Lean statements for six problems address continuous selections, function spaces and covers. On an infinite Hausdorff space a continuous selector on nonempty closed sets need not yield a coarser linear order topology making every nonempty closed set have a least element. Sequential compactness suffices. Problem 478 assumes $\aleph_\omega<\mathfrak c$.

## 定理入口 / Results

| 结果与源码 / Source | 类型 / Result | 证据 / Evidence |
|---|---|---|
| [361 · 弱 Whyburn 性 / weak Whyburn property](Conjectures/BookProblems/BookProblem361.lean#L347) | 证明 / Proof | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter15.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-361) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_34f0c2a65a6d52ac0ea1d1c11351d4cd) |
| [383 · 有限选择 / finite selections](Conjectures/BookProblems/BookProblem383.lean#L524) | 证明 / Proof | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter17.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-383) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_298b2b50f9b5a7957ec652fd0110a3f8) |
| [388 · 一般情形 / general case](Conjectures/Cuts/Refutec6a9da153381d040b6983ba2.lean#L1006) | 反例 / Refutation | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter17.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-388) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_417cb1465168c72ee82172917d2bc50a) |
| [389 · 序列紧情形 / sequentially compact case](Conjectures/BookProblems/BookProblem389.lean#L689) | 证明 / Proof | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter17.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-389) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_50e199cc7eff7230ba65aafbca04fdc3) |
| [391 · 闭开子集 / clopen variant](Conjectures/Cuts/Refutee7de13b7975c1a2836e34298.lean#L255) | 反例 / Refutation | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter17.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-391-clopen) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_21ee1537a9bc4a316d355768d3afe381) |
| [478 · 覆盖性质 / covering properties](Conjectures/BookProblems/BookProblem478.lean#L601) | 证明 / Proof | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter26.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-478) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_c5e3e5046f13108d272286f8a0641ce5) |
| [391 · 全空间选择值 / selector values](Conjectures/Cuts/Refuteebe69dfc5c609b30f46f1123.lean#L309) | 反例 / Refutation | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/Books/OpenProblemsInTopologyII/Chapter17.lean) · [任务](https://www.goldbach.tech/problems/book-problems/api/task?lemma=L-book-problems-book-problem-391) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_9c6b81d550d4c8e93b38254293876dd0) |

## 背景与方法 / Context and proof

题号沿用 Elliott Pearl 主编的 *Open Problems in Topology II* 第 15、17、26 章。选择均使用 Vietoris 拓扑。弱于原拓扑允许二者相等。参见 [Gutev 与 Nogura 的问题](https://doi.org/10.4995/agt.2004.1995) 和 [Gutev 的闭集选择讨论](https://arxiv.org/abs/2606.01431)。

| 题号 | 形式化结论及关键步骤 |
|---|---|
| 361 | 对 Polish 空间 $X$，紧开拓扑下 $C(X,\mathbb R)$ 中每个非闭集 $A$ 都有 $B\subseteq A$ 使 $\overline B\setminus A$ 恰为单点。用 Baire 空间的有限前缀控制共尾紧集，再作对角合并。 |
| 383 | 构造无限 Hausdorff 空间，在至多两点的非空子集上有连续选择，在至多三点时没有。实数上的三相星形邻域允许两点比较，三点选择会与循环移位矛盾。 |
| 388 | 反例在首个不可数序数上连接三元组，能对非空闭集连续选择，却排除任何较弱的线序拓扑。 |
| 389 | 对序列紧的无限 Hausdorff 空间，从闭集选择限制出的两点选择构造序。承接 Motooka 与 Yamauchi 的切分方法，再用闭集上的连续性和序列紧性排除无最小元的闭集。 |
| 391 | 同一构造给出两个反例。分裂非负射线给出无限、Hausdorff、全分离且有非空闭集连续选择的空间，其中一个非空开集不含任何非空闭开子集。所有连续选择在全空间上的取值也避开此开集，故这些值不稠密。 |
| 478 | 假设 $\aleph_\omega<\mathfrak c$，存在所有单点均为 $G_\delta$ 的 Tychonoff 空间，满足线性 Lindelöf 性却非 Lindelöf。用序数积、互异实数标签和紧集投影控制递增开覆盖。该基数不等式是定理前提。 |

## 构建与核验 / Reproduction

从 [Goldbach 固定快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/063cd2f811674319542414fa296c354e4dbf7b36/lean) 提取传递依赖，保留原模块名、[工具链](lean-toolchain) 和 [依赖锁](lake-manifest.json)。Mathlib 锁定在 [fc4f59e5](https://github.com/leanprover-community/mathlib4/commit/fc4f59e577feb1a4956671bc04ac18aaaf8cd842)。在装有 Git、elan 和 Python 3.9+ 的独立目录执行以下命令。

```bash
git clone https://github.com/OurGoldbachProofs/topology-selection-and-covering.git
cd topology-selection-and-covering
python3 audit_check.py
lake exe cache get
lake env lean --version
lake build
lake env lean Audit.lean > audit.txt
lake env lean AuditDensity.lean > density.txt
python3 audit_check.py audit.txt density.txt
```

[Results.lean](Results.lean) 汇集六个入口。第 391 题的两份源码各自定义了同名的 `Split391` 对象，因此选择值稠密性反例由 [AuditDensity.lean](AuditDensity.lean) 单独导入并审计。两个审计入口均在默认构建内。[Audit.lean](Audit.lean) 对顶层定理和关键引理运行 `#check` 和 `#print axioms`。原平台回执中顶层定理的公理只有 `propext`、`Classical.choice`、`Quot.sound`，无 `sorryAx`。定理显式前提以源码为准。[核验程序](audit_check.py) 比对文件集合与哈希，并检查公理输出。[Linux 工作流](.github/workflows/verify.yml) 在新检出中复用 Mathlib 缓存，从源码构建本仓模块。平台回执与本仓运行分别记录。

### 独立核验结果 / Independent verification

[GitHub Actions #50286916213](https://github.com/OurGoldbachProofs/topology-selection-and-covering/actions/runs/50286916213) 于 2026-12-18 11:37:09 UTC 成功完成。核验提交 [`baf67e2767`](https://github.com/OurGoldbachProofs/topology-selection-and-covering/commit/baf67e2767b12fbdbf6ac0c47e050d2d758ada20)。Linux x86-64，Lean 4.36.0，编译器 `611c117bfaf7`。复用 Mathlib 缓存，重新编译 7 个本仓证明文件。`lake build`、Lean 审计入口和哈希检查均以 0 退出。共核对 17 个声明，公理均为 `propext`、`Classical.choice`、`Quot.sound`。[逐项公理输出](AXIOMS.md)

The other entries establish weak Whyburn for real-valued continuous functions on Polish spaces with the compact-open topology (361), separate selections through sizes two and three (383), and give a totally separated Hausdorff example with a continuous closed-set selector, non-dense whole-space selector values and no clopen π-base (391). Under $\aleph_\omega<\mathfrak c$, the example in 478 is Tychonoff and linearly Lindelöf, has $G_\delta$ singletons and fails to be Lindelöf.

## 贡献与时间 / Contributions

以下均为 **2026-12-16 UTC**。Git 作者时间来自原提交。平台完成时间来自验收回执，PR 创建和合并时间来自 GitHub 服务器。

| 内容 | 原提交者与源码 | Git 作者时间 | 平台验收 | PR 与创建时间 | 合并 |
|---|---|---|---|---|---|
| 361 · 弱 Whyburn 性 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/068b895968b0258351881f1b1fd1ce4f8a0a2798) · [`068b89596`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/068b895968b0258351881f1b1fd1ce4f8a0a2798/lean/Conjectures/BookProblems/BookProblem361.lean) | 06:48:23 | [06:45:08](https://www.goldbach.tech/api/v1/submissions/sub_34f0c2a65a6d52ac0ea1d1c11351d4cd) | [#11675](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11675) · 06:48:29 | [06:48:33](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/75feaaf1155b185ec28908e5bcf4902a8cbb97dc) |
| 383 · 有限选择 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/b69c2c245b23f5333186fb928fa840e5441ba009) · [`b69c2c245`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/b69c2c245b23f5333186fb928fa840e5441ba009/lean/Conjectures/BookProblems/BookProblem383.lean) | 07:08:11 | [07:05:51](https://www.goldbach.tech/api/v1/submissions/sub_298b2b50f9b5a7957ec652fd0110a3f8) | [#11681](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11681) · 07:08:18 | [07:08:21](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/1a1a84e767c20e8ce827c493a6edbab8b35d5a28) |
| 388 · 一般情形 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/370d89f64a159170609685827c5e60b0b45062c0) · [`370d89f64`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/370d89f64a159170609685827c5e60b0b45062c0/lean/Conjectures/Cuts/Refutec6a9da153381d040b6983ba2.lean) | 07:24:47 | [07:22:17](https://www.goldbach.tech/api/v1/submissions/sub_417cb1465168c72ee82172917d2bc50a) | [#11688](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11688) · 07:24:53 | [07:24:56](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/d7097fe3a7f2b203b7e93d0fa5586891d1b6887b) |
| 389 · 序列紧情形 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/a02af6efcac6913c7ec10b6cfc31b17c5729be8e) · [`a02af6efc`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a02af6efcac6913c7ec10b6cfc31b17c5729be8e/lean/Conjectures/BookProblems/BookProblem389.lean) | 09:08:51 | [09:08:01](https://www.goldbach.tech/api/v1/submissions/sub_50e199cc7eff7230ba65aafbca04fdc3) | [#11716](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11716) · 09:08:57 | [09:09:02](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/5bd11d2dee6450e2ec673e9643145bbdba6b3f97) |
| 391 · 闭开子集 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/cf2b3ef84b3da9c1fbde11c0f0880c2e04deddec) · [`cf2b3ef84`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/cf2b3ef84b3da9c1fbde11c0f0880c2e04deddec/lean/Conjectures/Cuts/Refutee7de13b7975c1a2836e34298.lean) | 06:57:10 | [06:55:08](https://www.goldbach.tech/api/v1/submissions/sub_21ee1537a9bc4a316d355768d3afe381) | [#11678](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11678) · 06:57:18 | [06:57:21](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/a546b20b94b643cba4815c35971c27e984b12937) |
| 478 · 覆盖性质 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/8a77a6512d88d9610fad818cf25d276ef07dfb32) · [`8a77a6512`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8a77a6512d88d9610fad818cf25d276ef07dfb32/lean/Conjectures/BookProblems/BookProblem478.lean) | 09:22:41 | [09:20:47](https://www.goldbach.tech/api/v1/submissions/sub_c5e3e5046f13108d272286f8a0641ce5) | [#11720](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11720) · 09:22:46 | [09:22:49](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/95cdc37c443dad8ca5ea4e445bf52c15d80a8176) |
| 391 · 全空间选择值 | [@kamyururi](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/b7ae6dcdee8dd8377149453a83a851a1075e9fbf) · [`b7ae6dcde`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/b7ae6dcdee8dd8377149453a83a851a1075e9fbf/lean/Conjectures/Cuts/Refuteebe69dfc5c609b30f46f1123.lean) | 06:57:10 | [06:55:44](https://www.goldbach.tech/api/v1/submissions/sub_9c6b81d550d4c8e93b38254293876dd0) | [#11678](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11678) · 06:57:18 | [06:57:21](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/a546b20b94b643cba4815c35971c27e984b12937) |

[来源清单](provenance.json) 保存完整提交号、任务与提交回执、模型登记、文件哈希和合并记录。迁移保留证明字节和原作者，另加构建、审计和说明文件。历史优先权不在本次核验范围内。

## 引用与许可 / Citation and license

引用时请列出对应贡献者、表中原始提交和本仓所用版本。源码沿用 [Apache-2.0](LICENSE)。保留原文件中的署名与第三方说明。题面改编自 The Formal Conjectures Authors 的 [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures/tree/3bc39c3ca064f803f3c959ece04039846e6b3b33)，采用 Apache-2.0。

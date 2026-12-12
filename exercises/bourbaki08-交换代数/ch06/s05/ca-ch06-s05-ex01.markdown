## 题面

**第 1 题** ¶

设 A 为整环，K 为其分式域，T 为 A 上的线性拓扑（第三章 § 2，习题 21）。

**(a)** 要使 $\mathcal{T}$ 下 0 的邻域构成某个与 K 的环结构相容的拓扑 $\mathcal{T}_{\mathrm{K}}$ 在 0 处的基本邻域系，其充要条件是 $\mathcal{T}$ 为拓扑 $\mathcal{T}_{u}(\mathrm{A})$（第三章 §2，习题 24）；此时相对于 $\mathcal{T}_{\mathrm{K}}$，A 是有界子集，而 $\mathcal{T}_{\mathrm{K}}$ 是局部有界的 Hausdorff 拓扑（一般拓扑，第三章 §6，习题 12 与 20 (e)）。K 关于 $\mathcal{T}_{\mathrm{K}}$ 完备（分别线性紧、严格线性紧（第三章 §2，习题 21））的充要条件是 A 关于 $\mathcal{T}$ 具有相应性质。

**(b)** 拓扑 （其中 $\mathcal{T}_{\mathbf{K}}$）与 $\mathcal{T} = \mathcal{T}_u(\mathbf{A})$ 的域结构相容的充要条件是 $\mathbf{K}$ 的 Jacobson 根  满足 $\Re(\mathbf{A})$。$\mathbf{A}$$\neq 0$。

## 解答

**(a)** 在 $A\subsetneq K$ 且排除离散拓扑的情形下，$A$ 必是开子群，乘以任意 $a\in K^\times$ 都是自同胚，故每个非零主理想 $aA\subset A$ 都开。每个非零理想含一个这样的主理想，反过来，线性邻域基中的理想均非零。于是诱导拓扑就是 $\mathcal T_u$。离散拓扑本身也是一个延拓，必须单列。若 $A=K$，由非零理想定义的 $\mathcal T_u$ 是平凡拓扑，须排除这一情形才能断言 Hausdorff。

反过来，取所有 $aA$（$0\ne a\in A$）为 $K$ 的零邻域基。它们对有限交向下有向。若 $x=b/c$，则 $x(caA)\subset aA$。此外 $(aA)(aA)\subset aA$，所以乘法连续。因 $(aA)A\subset aA$，$A$ 是有界开子环。若 $0\ne z\in\bigcap_{a\ne0}aA$，则 $z\in A$，且对所有非零 $t\in A$ 有 $z\in ztA$，这使 $A$ 成为域，矛盾。完备性在开子群及全群之间等价，因为开子群也是闭的，而且每个 Cauchy 滤子最终落在一个开子群的陪集中。

按 $A$-模意义理解 $K$ 的线性紧性时，开闭子模 $A$ 与离散商 $K/A$ **同时**线性紧，才等价于 $K$ 线性紧（严格线性紧也有相同的扩张判据）。题面只要求 $A$ 线性紧的充分方向不成立。取无限域 $k$ 与 $A=k[[X,Y]]$。其 $(X,Y)$-进拓扑线性紧，每个理想在此拓扑中闭，故即使赋予离散拓扑，$A$ 也线性紧。取互不缔合的素元 $p_i=X-c_iY$（$c_i\in k$ 两两不同）；$K/A$ 包含 $\bigoplus_i A(1/p_i+A)\simeq\bigoplus_i A/(p_i)$。直和性由乘以有限分母积后逐个模 $p_i$ 验证。该直和是离散商 $K/A$ 的闭子模，却不线性紧：要求前 $n$ 个分量均取给定的非零值所得陪集有有限交性质，全部相交则要求无限支撑。

严格线性紧的原等价对 $A\subsetneq K$ 成立。若 $A$ 严格线性紧，则它是局部环（线性紧交换环的局部分解用于整环），记极大理想为 $\mathfrak m$。对每个非零 $a$，$A/aA$ 是 Artin 环，故某次 $\mathfrak m$ 幂包含于 $aA$。又每个 $\mathfrak m^n$ 非零，所以 $\mathcal T_u$ 为 $\mathfrak m$-进拓扑。$A/\mathfrak m^2$ 是 Artin 环，故 $\mathfrak m/\mathfrak m^2$ 有限维。完备分离且余切空间有限维的局部环是 Noether 环（等价地，其分次环由有限多个一次元生成，再用完备性提升理想的生成元）。固定 $0\ne t\in\mathfrak m$；有 $K=A[1/t]$，而 $K/A$ 为 $\mathfrak m$-幂挠模，且其 socle 包含在 $(t^{-1}A)/A\simeq A/tA$ 中，故有限维。该 socle 在 $K/A$ 中本质。设 $E$ 为剩余域的内射包，延拓 socle 到有限直和 $E^r$ 的嵌入，所得 $K/A\to E^r$ 仍单射。完备 Noether 局部环的剩余域内射包是 Artin 模（Matlis 对偶定理），故离散的 $K/A$ 是 Artin 模，由扩张判据得 $K$ 严格线性紧。反向由 $A$ 的闭性即得。

**(b)** 英文原文的条件为 $\operatorname{Jac}(A)\ne(0)$。若取逆在 $1$ 连续，则对某个 $0\ne d\in A$、每个 $x\in dA$，$1+x\ne0$ 且 $(1+x)^{-1}\in A$。因此 $1+dA\subset A^\times$，即 $dA\subset\operatorname{Jac}(A)$。反之取这样的 $d$。给定 $0\ne a\in A$，若 $x\in adA$，则 $1+x$ 是 $A$ 的单位且 $(1+x)^{-1}-1=-x/(1+x)\in aA$，这证明取逆在 $1$ 连续，平移到乘法群中任一点即得结论。

---

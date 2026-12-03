## 题面

设 $(T_{\iota})_{\iota \in I}$ 为一族紧空间，且对每个 $\iota \in I$，设 $\mu_{\iota}$ 为 $T_{\iota}$ 上总质量等于 1 的正测度。设 $T$ 为乘积空间 $\prod_{\iota \in I} T_{\iota}$，

$\mu$ 为 T 上的乘积测度 $\bigotimes \mu_{\iota}$（Ch. III, §4, No. 5）。

**a)** 对每个 $\iota \in I$，设 $K_{\iota}$ 为 $T_{\iota}$ 的紧子集；证明若 $K = \prod_{\iota \in I} K_{\iota}$，则 $\mu(K) = \prod \mu_{\iota}(K_{\iota})$。

**b)** 设 M 为 T 的紧子集。证明存在 I 的可数子集 J，使得令 H = I - J，$T_{J} = \prod_{\iota \in J} T_{\iota}$，$\mu_{J} = \bigotimes_{\iota \in J} \mu_{\iota}$，$T_{H} = \prod_{\iota \in H} T_{\iota}$ 时，有 $M \subset N \times T_{H}$，其中 N 是 $\mu_{J}$ -可测的 $T_{J}$ 子集，且 $\mu_{\mathrm{J}}(\overline{\mathrm{N}}) = \mu(\mathrm{M})$。（指出：对每个 n > 0，存在 M 的一个开邻域，它是有限个初等集的并，其测度与 $\mu(\mathrm{M})$ 之差小于 1/n。）由此推出：对几乎每个 $x \in N$，截面 $\mathrm{M}(x) \subset \mathrm{T}_{\mathrm{H}}$（当把 T 与乘积 $T_{J} \times T_{H}$ 等同时）包含诸测度 $\mu_{\iota}$（$\iota \in H$）的支集的乘积（利用 Lebesgue--Fubini 定理）。

**c)** 证明：若 I 可数，且对每个 $\iota \in I$，$A_{\iota}$ 是 $\mu_{\iota}$ -可测的 $T_{\iota}$ 子集，则集合 $A = \prod_{\iota \in I} A_{\iota}$ 是 $\mu$ -可测的，且 $\mu(A) = \prod_{\iota \in I} \mu_{\iota}(A_{\iota})$。

**d)** 假设 I 不可数。对每个 $\iota \in I$，设 $A_{\iota}$ 为 $\mu_{\iota}$ -可测的 $T_{\iota}$ 子集。为使 $A = \prod_{\iota \in I} A_{\iota}$ 是 $\mu$ -可测的，必须且只需处于

下述两种情形之一：$1^{\circ}\prod_{\iota \in I}\mu_{\iota}(A_{\iota}) = 0;2^{\circ}A_{\iota}$ 包含测度

$\mu_{\iota}$ 的支集，但可能除去属于 I 的某个可数子集的指标 $\iota$。在这两种情形的每一种，$\mu(A) = \prod_{\iota \in I} \mu_{\iota}(A_{\iota})$。（假设不处于前述两种情形的任一种，

证明可化归于 $\mu_{\iota}(\mathrm{A}_{\iota}) = 1$（对所有 $\iota \in \mathrm{I}$）的情形。利用 $b$，证明 A 与 T-A 都不能包含具有非零测度的紧集。）

## 解答

---

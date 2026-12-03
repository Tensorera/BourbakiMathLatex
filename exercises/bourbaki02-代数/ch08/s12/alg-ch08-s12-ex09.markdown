## 题面

设 A 与 B 是 K-代数，M 是一个自由 A-模，N 是一个 B-模。

a) 证明典范同态 $\vartheta$（从 $\mathrm{End}_{\mathrm{A}}(\mathrm{M})\otimes \mathrm{End}_{\mathrm{B}}(\mathrm{N})$ 到 $\mathrm{End}_{\mathrm{A}\otimes \mathrm{B}}(\mathrm{M}\otimes \mathrm{N})$）的像是环 $\mathrm{End}_{\mathrm{A}\otimes \mathrm{B}}(\mathrm{M}\otimes \mathrm{N})$ 的一个稠密子环。

b) 若 B-模 N 的位似环在其双交换子中稠密，则 $(A \otimes B)$ -模 $M \otimes N$ 的位似环亦然。

c) 假设存在 N 的一个元素 y 与 N 的自同态的一个序列 $(v_{n})$，使得诸元素 $v_{n}(y)$ 生成 K 上的一个无限维向量空间。证明映射 $\vartheta$ 不是满射。

## 解答

选 $M=\bigoplus_{j\in I}Ae_j$ 的基，则 $M\otimes_K N$ 可视为 $(A\otimes_K N)^{(I)}$。

**(a)** 设 $F$ 是一个 $A\otimes B$ 线性自同态。给定有限多输入，各输入只涉及有限多个基指标 $j$ 和有限多个向量 $y\in N$。每个映射 $y\mapsto F(e_j\otimes y)$ 是 $B$ 线性的。对这些有限的 $j,y$，其值只涉及有限多个目标基指标，且在第一张量因子只涉及有限维的系数空间。取该空间的一组 $K$ 基，用延拓到 $A$ 的坐标线性泛函抽取各个系数，即得到若干 $B$ 线性自同态 $v:N\to N$。每个对应的第一因子映射可取为某个 $A$ 线性映射，它只将一个 $e_j$ 送到某个系数乘某个 $e_i$，其余基向量送零。因此一个有限和 $\sum u\otimes v$ 在所有给定 $e_j\otimes y$ 上与 $F$ 相等。由 $A$ 线性，它也在给定输入上与 $F$ 相等。这就是有限拓扑中的稠密性。

**(b)** 设 $T$ 在 $M\otimes N$ 的双交换子中。通过与基坐标投影、基指标间的矩阵单位交换，$T$ 必在每个直和项 $A\otimes N$ 上按同一个算子 $T_0$ 作用。它与第一因子上的所有右乘、第二因子上的所有 $v\in\operatorname{End}_B(N)$ 交换（这些都是 $A\otimes B$ 线性自同态）。故 $T_0$ 由 $y\mapsto T_0(1\otimes y)$ 决定，且这个映射与这些 $v$ 相容。

给定有限多个 $y$，取覆盖其像的第一因子系数的一组 $K$ 基 $a_1,\dots,a_t$。用坐标线性泛函抽取 $y\mapsto T_0(1\otimes y)$ 的系数，得到 $N$ 上的映射 $w_\ell$，各自与 $\operatorname{End}_B(N)$ 交换。由假设，可取 $b_\ell\in B$ 使其作用在这些 $y$ 上与 $w_\ell$ 相同。于是 $\sum_\ell a_\ell\otimes b_\ell$ 的作用在这些 $1\otimes y$ 上与 $T_0$ 相同。利用基坐标及与右乘相容性，它也在对应的任意指定有限输入上与 $T$ 相同，证明所求稠密性。$M=0$ 的情形显然。

**(c)** 这个断言需要 $M$ 有无限基。若 $M=A=K$，则 $\vartheta$ 已是同构，即使例如取 $B=K$、$N$ 无限维且给定非零 $y$ 可用自同态将其送到任意多独立向量。

在无限基的情形，取互异的基指标 $j_n$，定义 $F(e_{j_n}\otimes z)=e_{j_n}\otimes v_n(z)$，在其余基项上取零。它是 $A\otimes B$ 线性的。若 $F=\sum_{\ell=1}^r u_\ell\otimes w_\ell$，则对于每个 $n$，对 $F(e_{j_n}\otimes y)$ 取第 $j_n$ 坐标，再在 $A$ 因子用一个取 $1$ 为 $1$ 的 $K$ 线性泛函，得知 $v_n(y)$ 属于 $w_1(y),\ldots,w_r(y)$ 张成的固定有限维空间，矛盾。

---

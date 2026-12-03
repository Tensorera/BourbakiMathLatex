## 题面

**第 9 题**

在以下习题中，用 B* 表示 A-模 Hom $_{A}$(B, A)，并赋予其自然的 B-模结构。

设 A 为环，n 为整数，S 为代数 $A[X_{1},\ldots,X_{n}]$（相应地，$A[[X_{1},\ldots,X_{n}]]$），a 为 S 的一个由对 S 完全割的序列 $\mathbf{P}=(\mathbf{P}_{1},\ldots,\mathbf{P}_{n})$ 生成的理想。令 $B=S/a$，并用 $\pi$ 表示 S 到 S/a 上的典范同态。假设 A-模 B 是有限型自由的。我们旨在证明 B-模 $B^{*}$ 是秩 1 自由的，且 B 在 A 上的微差理想由 $\pi(\det(\frac{\partial P_{i}}{\partial X_{j}}))$ 生成。

**a)** 令 $C = S \otimes_{A} B$，并令 $\xi_{i} = X_{i} \otimes 1 - 1 \otimes \pi(X_{i})$（$1 \leqslant i \leqslant n$）。用 $\varphi : C \to B$ 表示满足 $\varphi(P \otimes b) = \pi(P)b$ 的 A-代数同态。证明 $\varphi$ 的核由序列 $\boldsymbol{\xi} = (\xi_{1}, \ldots, \xi_{n})$ 生成，且该序列对 C 是完全割的。

**b)** 设 $(c_{ij}) \in \mathbf{M}_{n}(\mathbf{C})$ 为满足 $P_{i} \otimes 1 = \sum_{j} c_{ij} \xi_{j}$ 的矩阵。证明等式 $\pi(\frac{\partial P_{i}}{\partial X_{j}}) = \varphi(c_{ij})$。

**c)** 矩阵 $(c_{ij})$ 定义复形的一个态射 $\mathbf{K}_{\bullet}(\mathbf{P},\mathrm{C})\to\mathbf{K}_{\bullet}(\boldsymbol{\xi},\mathrm{C})$（A, X, 第~151 页），从而给出 S-模复形的一个态射 $u:\mathbf{K}_{\bullet}(\mathbf{P},\mathrm{S})\to\mathbf{K}_{\bullet}(\boldsymbol{\xi},\mathrm{C})$。同态 $u_{n}:S\to C$ 把 $1_{S}$ 映到 C 的元素 $d=\det(c_{ij})$。

**d)** 设 $v: \mathrm{Hom}_{\mathrm{S}}(\mathrm{C}, \mathrm{S}) \otimes_{\mathrm{C}} \mathrm{B} \to \mathrm{B}$ 为满足 $v(f \otimes 1) = \pi(f(d))$ 的 B-线性同态；证明 $v$ 是同构（把 $v$ 与 $\mathrm{H}^n(\mathrm{Homgr}_{\mathrm{S}}(u, 1_{\mathrm{S}}))$ 等同，并注意复形 $\mathbf{K}_{\bullet}(\mathbf{P}, \mathrm{S})$ 与 $\mathbf{K}_{\bullet}(\boldsymbol{\xi}, \mathrm{C})$ 中的每一个都给出 B 的一个由有限型自由 S-模组成的分解）。

**e)** 考虑复合映射 $t: \mathrm{Hom}_{\mathrm{A}}(\mathrm{B}, \mathrm{A}) \to \mathrm{Hom}_{\mathrm{S}}(\mathrm{C}, \mathrm{S}) \to \mathrm{B}$，其中第一个箭头由纯量扩张得到，第二个由 $v$ 得到。证明 $t$ 是 B-线性且双射的（把 $\mathrm{Hom}_{\mathrm{S}}(\mathrm{C}, \mathrm{S})$ 与 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{B}, \mathrm{A}) \otimes_{\mathrm{B}} \mathrm{C}$ 等同）。

**f)** 证明公式 $t(\mathrm{Tr}_{\mathrm{B / A}}) = \varphi (d)$（用 $d$ 与 $\mathrm{Tr}_{\mathrm{B / A}}$ 由 B 的一个基及 $\mathrm{B}^*$ 的对偶基表出，参见习题 7, a)）。

**g)** 由 b)、e) 与 f) 推出 B 在 A 上的微差理想由 $\pi(\det(\frac{\partial P_i}{\partial X_j}))$ 生成。

## 解答

---

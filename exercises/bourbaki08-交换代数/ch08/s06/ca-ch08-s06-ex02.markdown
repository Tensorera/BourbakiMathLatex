## 题面

**第 2 题**

设 A 为一个环，$\mathcal{F} = (\mathcal{F}_i)_{i \in \mathbf{Z}}$ 为 A 的递减滤过，且 $\mathcal{F}_i = \mathbf{A}$ 对 $i \leqslant 0$ 成立。令 $\mathcal{A}$ 为 $\bigoplus_{i \in \mathbf{Z}} \mathcal{F}_i \cdot v^{-i}$ 在 $\mathbf{A}[v, v^{-1}]$ 中的子环，令 $\mathrm{gr}_{\mathcal{F}}(\mathbf{A})$ 为

该滤过环 (A, F) 的伴随分次环。

**a)** 证明同态 $f: \mathcal{A} \to \mathrm{gr}_{\mathcal{F}}(\mathbf{A})$ 由 $f\left(\sum_{i} a_i v^{-i}\right) = \sum_{i} \overline{a}_i$ 定义，其中 $\overline{a}_i$ 是 $a_i$ 在 $\mathcal{F}_i / \mathcal{F}_{i+1}$ 中的类，并诱导出 $\mathcal{A}/v. \mathcal{A}$ 与 $\mathrm{gr}_{\mathcal{F}}(\mathbf{A})$ 之间的同构。

**b)** 证明对于 A 的每个可逆元素 $v_{0}$，由下式定义的同态 $e_{v_{0}}: \mathcal{A} \to \mathbf{A}$

$$
e _ {v _ {0}} (\sum a _ {i} v ^ {- i}) = \sum a _ {i} v _ {0} ^ {- i}
$$

诱导出 $\mathcal{A}/(v - v_{0})\mathcal{A}$ 与 A 之间的同构。

**c)** 证明 $\mathcal{A}/\mathrm{A}[v]$ 是挠 $\mathrm{A}[v]$-模。

**d)** 现在假设 A 含有域 k，证明复合态射

$$
k [ v ] \rightarrow \mathrm{A} [ v ] \rightarrow \mathcal {A} \quad (\text {where } \mathrm{A} [ v ] = \bigoplus_ {i \leqslant 0} \mathcal {F} _ {i}. v ^ {- i})
$$

使 $\mathcal{A}$ 成为无挠的 k[v]-模。推出 $\mathcal{A}$ 是平坦的 k[v]-模。

**e)** 假设 A 是局部环，极大理想为 m，并含有域 k，使得 A（作为加法群）是 k 与 m 的直和。证明 A 存在理想 S，使得 $\mathcal{A}$ 是 k[v] 与 S 的直和（我们置 $\mathcal{F}_{i} = m^{i}$ 对每个 $i \in \mathbf{Z}$ 成立）。

## 解答

**a)** 乘法相容由 $\mathcal F_i\mathcal F_j\subseteq\mathcal F_{i+j}$。每个齐次商可从对应项提升，故 $f$ 满射；其核是 $\bigoplus_i\mathcal F_{i+1}v^{-i}=v\mathcal A$。

**b)** 逐项求值是环满射（常数在定义域）。对每一项，$a_i(v^{-i}-v_0^{-i})$ 被 $v-v_0$ 整除，且其商仍在 $\mathcal A$：若 $i>0$，除式的负幂只到 $v^{-i}$，而 $a_i\in\mathcal F_i\subseteq\mathcal F_j$ 对所有 $j\le i$；若 $i\le0$，就是普通多项式除法。逐项相加，$\sum a_i v^{-i}$ 模 $(v-v_0)$ 等于其值，得到恰当的核。

**c)** 每个 Laurent 多项式乘足够大的 $v$ 幂都进入 $A[v]$，故该商逐元素被 $v$ 的某个幂杀掉。

**d)** $A[v,v^{-1}]$ 在 $k[v]$ 上无挠（取 $A$ 的一组 $k$-基即见），故其子模 $\mathcal A$ 无挠。PID 上无挠模平坦，得结论。

**e)** 应取 $\mathcal A$ 的理想。逐系数取剩余映射 $A\to k$，正次过滤项 $\mathfrak m^i$ 全被杀掉，得到环同态 $\mathcal A\to k[v]$。它限制在 $k[v]$ 上是恒等，故其核 $S$ 为理想且 $\mathcal A=k[v]\oplus S$。

---

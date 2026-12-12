## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

若 E 是有限维的 $\mathfrak{s}$-模，且 $n$ 为一个整数，记 $a_{n}$ 为 $H_{\mathrm{E}}$ 的特征值为 $n$ 的特征子空间的维数。记 $c_{\mathrm{E}}(\mathrm{T})$ 为 $\mathbf{Z}[\mathrm{T},\mathrm{T}^{-1}]$ 中由 $c_{\mathrm{E}}(\mathrm{T}) = \sum_{n\in \mathbf{Z}}a_n\mathrm{T}^n$ 定义的元素。

**a)** 按习题 5 定义 $\mathrm{L}_m$。证明

$\dim \mathrm{L}_m = a_m - a_{m + 2}$ 对每个整数 $m\geq 0$

推出，$c_{\mathrm{E}}(\mathrm{T}) = c_{\mathrm{E}'}(\mathrm{T})$ 当且仅当 E 与 $E'$ 同构。利用第 VII 章 §3 的习题 18 e) 重新得到这一结果。

**b)** 证明 $c_{E\oplus F} = c_{E} + c_{F}$ 和 $c_{E\otimes F} = c_{E}.c_{F}$。

**c)** 有 $c_{\mathrm{V}(m)}(\mathrm{T}) = (\mathrm{T}^{m + 1} - \mathrm{T}^{-m - 1}) / (\mathrm{T} - \mathrm{T}^{-1})$。

$d)$ 由 $a$、$b$、$c)$ 推出：如果 $m \geq m' \geq 0$，则 $\mathfrak{s}$-模 $\mathrm{V}(m) \otimes \mathrm{V}(m')$ 同构于

$$
\mathrm{V} (m + m ^ {\prime}) \oplus \mathrm{V} (m + m ^ {\prime} - 2) \oplus \mathrm{V} (m + m ^ {\prime} - 4) \oplus \dots \oplus \mathrm{V} (m - m ^ {\prime}).
$$

若 $m$ 为 $\geq 0$，则 $\mathfrak{s}$-模 $\mathbf{S}^2\mathrm{V}(m)$ 同构于

$$
\mathrm{V} (2 m) \oplus \mathrm{V} (2 m - 4) \oplus \mathrm{V} (2 m - 8) \oplus \dots \oplus \left\{ \begin{array}{l l} \mathrm{V} (0) & \text {if m is even} \\ \mathrm{V} (2) & \text {if m is odd} \end{array} \right.
$$

且 $\mathfrak{s}$-模 $\bigwedge^2\mathrm{V}(m)$ 同构于

$$
\mathrm{V} (2 m - 2) \oplus \mathrm{V} (2 m - 6) \oplus \mathrm{V} (2 m - 10) \oplus \dots \oplus \left\{ \begin{array}{l l} \mathrm{V} (2) & \text {if m is even} \\ \mathrm{V} (0) & \text {if m is odd.} \end{array} \right.
$$

## 解答

**a)** 在 $V(r)$ 里非负权 $m$ 出现一次，恰当 $r\ge m$ 且 $r-m$ 偶。因此 $a_m=\sum_{j\ge0}\dim L_{m+2j}$，相邻两式相减得结论。于是字符决定所有单模重数。也可由第 VII 章 §3 习题 18(e) 得到：$kH$ 是 split Cartan，字符相同即两模在 $kH$ 上同构，半单性给全 $\mathfrak s$-同构。

**b)、c)** 直和加权空间维数，张量积两因子的权相加，故字符分别相加和相乘。$V(m)$ 的权由 $m$ 到 $-m$ 每隔 $2$ 一次，求等比和得到所列分式。

**d)** 乘两个权和，比较相邻非负权的重数差，恰得 $V(m+m'-2j)$（$0\le j\le m'$）每个出现一次。等价地，将 $\sum_{j=0}^{m'}c_{V(m+m'-2j)}$ 乘以 $T-T^{-1}$，其分子是两段等比和，直接给 $c_{V(m)}c_{V(m')}(T-T^{-1})$。

当 $m=m'$，在两套变量的多项式模型中，令 $D=u_1v_2-v_1u_2$。$D$ 不变，$D^j u_1^{m-j}u_2^{m-j}$ 是分量 $V(2m-2j)$ 的非零最高权向量。交换两套变量作用为 $(-1)^j$，故对称平方取偶 $j$，外平方取奇 $j$，给出所求两个序列及末项。$m=0$ 时外平方为空直和。

---

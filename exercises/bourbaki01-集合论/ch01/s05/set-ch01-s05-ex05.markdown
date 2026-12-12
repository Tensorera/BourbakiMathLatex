## 题面

在所有§ 5的练习中， $\mathfrak{C}$ 表示一种平等主义理论。

设 $\pmb{R}$ , $\pmb{S}$ , $\pmb{T}$ 是 $\mathfrak{C}$ 中的关系，并令 $\pmb{x}$ 是一个字母。如果 $\pmb{R}$ 关于 $\pmb{x}$ 在 $\mathfrak{C}$ 中是函数性的，证明以下关系是 $\mathfrak{C}$ 中的定理 :

$$
(\text { 非   } (\exists x) (R \text {   且   } S)) \iff (\exists x) (R \text {   且   } (\text { 非   } S)),
$$

$(\exists x)(R \text{ 且 } (S \text{ 且 } T)) \Longleftrightarrow (\exists x)(R \text{ 且 } S) \text{ 且 } (\exists x)(R \text{ 且 } T)),$ $(\exists x)(R \text{ 且 } (S \text{ 或 } T)) \Longleftrightarrow ((\exists x)(R \text{ 且 } S) \text{ 或 } (\exists x)(R \text{ 且 } T)).$

## 解答

令 $t=\tau_x(R)$。函数性给 $R\{t\}$，且任何满足 $R$ 的见证都等于 $t$。因此对任意关系 $U$，$(\exists x)(R\land U)$ 等价于 $U\{t\}$：左推右用唯一性及等号代换，右推左用 $t$ 作见证。此论证可取新字母以避开 $U$ 的参数，不需要 $x$ 自身为非常量。

现在第一式两端分别化为 $\neg S\{t\}$ 与 $(\neg S)\{t\}$；第二式两端都化为 $S\{t\}\land T\{t\}$；第三式两端都化为 $S\{t\}\lor T\{t\}$。代入与布尔连结词交换（CS5），故三式均为定理。

---

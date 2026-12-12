## 题面

**第 13 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 k 有限。用 $k'$ 表示 k 的一个无限扩张。设 g 是 k 上的李代数。g 的秩记作 $\operatorname{rk}(\mathfrak{g})$ ，定义为 $k'$ -李代数 $g' = g \otimes_{k} k'$ 的秩；g 的元素称为正则的，若它在 $g'$ 中正则；这些定义不依赖于 $k'$ 的选取。证明：若

$$
\operatorname{Card} (k) \geq \dim \mathfrak {g} - \operatorname{rk} (\mathfrak {g}),
$$

$\mathfrak{g}$ 含有正则元（从而也含有嘉当子代数）。

（利用下述结果：若 $a$ 是 $k[\mathrm{X}_1, \ldots, \mathrm{X}_n]$ 的非零齐次元素，且 $\operatorname{Card}(k) \geq \deg(a)$ ，则存在 $x \in k^n$ 使得 $a(x) \neq 0$ 。）

## 解答

令 $n=\dim\mathfrak g$，将特征多项式 $\det(T-\operatorname{ad}x)$ 的 $T^i$ 系数记为齐次多项式 $a_i(x)$，次数 $n-i$。扩到任意无限域时，$a_i$ 作为多项式非零当且仅当作为函数非零。故秩 $r$ 是首个非零 $a_i$ 的指标，且 $x\in\mathfrak g$ 正则当且仅当 $a_r(x)\ne0$。这都独立于扩域选择。

设 $q=\#k$。证明题示齐次多项式结论：在每个变量中按 $X_i^q-X_i$ 化简得到每项各变量次数 $<q$ 的代表，同一 $k$-点取值不变。若原齐次次数 $d<q$，没有变化；若 $d=q$，唯一可能变化的单项式是 $X_i^q$，它们变为不同的一次项，其余仍为总次数 $q$ 的不同项。故非零齐次多项式所得代表仍非零。一个各变量次数 $<q$ 的多项式不可能在整个 $k^n$ 上为零，逐变量用单变量根数界归纳即可。因此 $\deg a_r=n-r\le q$ 时，有 $x\in\mathfrak g$ 使 $a_r(x)\ne0$。它在无限扩张中正则，故 $\mathfrak g^0(x)$ 扩域后为 Cartan 子代数；幂零性和正规化子的等式都可下降（正规化子为线性方程组的解空间），所以在 $k$ 上也是 Cartan 子代数。

---

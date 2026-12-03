## 题面

¶ 设 D 是一个体，V 是 D 上的一个无限维右向量空间，A 是环 $\mathrm{End}_{\mathrm{D}}(\mathrm{V})$ 的一个底座 $\mathfrak{s}$ 非零的稠密子环（VIII, 第 130 页，习题 8 与 9）。设 K 是 D 的中心的一个子域，B 是一个 K-代数。证明若 K-代数 $\mathrm{D}^{\circ} \otimes \mathrm{B}$ 的根非零，则 $\mathrm{A} \otimes \mathrm{B}$ 的根亦非零。（设 $\mathfrak{a}$ 为元素 $\sum u_{i} \otimes b_{i}$（属于 $\mathfrak{s} \otimes \mathrm{B}$）中满足 $\sum \langle u_{i}(x), x^{*} \rangle \otimes b_{i} \in \Re(\mathrm{D}^{\circ} \otimes \mathrm{B})$（对所有 $x \in \mathrm{V}$ 与 $x^{*} \in \mathrm{V}^{*}$）者所成之集。证明 $\mathfrak{a}$ 是 $\mathrm{A} \otimes \mathrm{B}$ 的一个双边理想，并利用 VIII, 第 167 页的习题 10, e) 与 VIII, 第 131 页的习题 9，证明它非零且包含在 $\mathrm{A} \otimes \mathrm{B}$ 的根中。）

## 解答

按通常的矩阵与算子复合约定，题面的「右 $D$ 向量空间」和 $D^\circ$ 不相配。右向量空间的秩一角环是 $D$，因为以基向量 $v$ 辨认 $vD$ 与 $D$ 后，右线性自同态是左乘 $d$，按通常次序复合。若保留右向量空间，下面的证明采用 $\mathfrak R(D\otimes_KB)$；若采用左 $D$ 向量空间，角环是 $D^\circ$，同一个证明给出题述的 $D^\circ\otimes_KB$ 版本。

以下按右空间记号，设 $J=\mathfrak R(D\otimes_KB)\ne0$，$R=A\otimes_KB$。对 $u=\sum_i u_i\otimes b_i\in\mathfrak s\otimes_K B$，令系数为
$$
c_u(x,\ell)=\sum_i\ell(u_i(x))\otimes b_i\in D\otimes_KB .
$$
取所有使每个 $c_u(x,\ell)$ 属于 $J$ 的 $u$ 构成 $\mathfrak a$。该条件与张量和表示无关。对 $a\otimes b\in R$ 左乘 $u$，所得系数为 $(1\otimes b)c_u(x,\ell\circ a)$；右乘所得为 $c_u(ax,\ell)(1\otimes b)$。二者都属于双边理想 $J$，故 $\mathfrak a$ 也是双边理想。

由 A.VIII.131 第 9 题，取一个秩一投影 $e\in\mathfrak s$，写作 $e(x)=v\ell_0(x)$，其中 $\ell_0(v)=1$，且对每个 $w\in V$，映射 $x\mapsto w\ell_0(x)$ 属于 $\mathfrak s$。若 $0\ne j=\sum_i d_i\otimes b_i\in J$，取 $u_i(x)=v d_i\ell_0(x)$，则
$$
c_u(x,\ell)=(\ell(v)\otimes1)\,j\,(\ell_0(x)\otimes1)\in J.
$$
而 $c_u(v,\ell_0)=j\ne0$，故 $u$ 是 $\mathfrak a$ 中的非零元。

最后，对任一 $u\in\mathfrak a$，它的有限多个系数算子 $u_i$ 属于 $\mathfrak s$，可由 A.VIII.131 第 9 题放在同一个有限秩角环 $eAe\simeq M_n(D)$ 中。用该角的像空间基向量和相应坐标泛函逐项求值，$u$ 在 $(e\otimes1)R(e\otimes1)\simeq M_n(D\otimes_KB)$ 中的每项都属于 $J$。所以 $u$ 属于这一角环的根 $M_n(J)$。角环的根等于 $e'\mathfrak R(R)e'$（$e'=e\otimes1$）：例如若 $z$ 在角环的根中，则对每个 $r\in R$，$1-rz$ 相对于 $e',1-e'$ 是下三角块矩阵，两个对角块都可逆，因此 $z\in\mathfrak R(R)$。故 $\mathfrak a\subset\mathfrak R(R)$，得到根非零。

---

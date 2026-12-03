## 题面

设 A 是一个伪环，即一个结合的但不必含单位元的 Z-代数，$\widetilde{A}$ 是由 A 通过添加单位元（III, §1, No. 2, 第 431 页）得到的 Z-代数；集合 $\widetilde{\mathrm{A}}$ 等于 $\mathbf{Z} \times \mathrm{A}$。把同态 $(n, a) \mapsto n$ 记作 $\varepsilon : \widetilde{\mathrm{A}} \to \mathbf{Z}$，并把同态 $\varepsilon^{*} : \mathrm{K}_{0}(\widetilde{\mathrm{A}}) \to \mathrm{K}_{0}(\mathbf{Z})$（它与 $\varepsilon$ 相伴）的核记作 $\mathrm{K}_{0}(\mathrm{A})$。

a) 证明若 A 含单位元，则 $\tilde{A}$ 同构于积环 $Z \times A$，且 $K_{0}(A)$ 的这一定义与 No. 8 中给出的定义相容。

b) 设 A 与 B 是伪环，$f: \mathrm{A} \to \mathrm{B}$ 是一个同态。设 $\widetilde{f}: \widetilde{\mathrm{A}} \to \widetilde{\mathrm{B}}$ 是由 $\widetilde{f}((n, a)) = (n, f(a))$ 定义的环同态。证明 $\widetilde{f}^*$ 把 $\mathrm{K}_0(\mathrm{A})$ 映到 $\mathrm{K}_0(\mathrm{B})$ 之中。把由 $\widetilde{f}^*$ 导出的同态记作 $f^*: \mathrm{K}_0(\mathrm{A}) \to \mathrm{K}_0(\mathrm{B})$。c) 假设 $f$ 是满射；用 $\mathfrak{a}$ 表示它的核，并把 $\mathfrak{a}$ 到 A 中的典范单射记作 $i$。证明序列

$$
\mathrm{K} _ {0} (\mathfrak {a}) \xrightarrow {i ^ {*}} \mathrm{K} _ {0} (\mathrm{A}) \xrightarrow {f ^ {*}} \mathrm{K} _ {0} (\mathrm{B})
$$

是正合的。若此外还存在伪环的同态 $s: B \to A$ 使得 $f \circ s = Id_{B}$，则 $i^{*}$ 是单射且 $f^{*}$ 是满射（对三元组 (A, B, C) 先取 (A, A, B) 再取 (D, Z, A)，应用习题 8）。

d) 证明习题 7 与 8 的结论可推广到伪环的情形。e) 用 $\mathbf{M}_{\infty}(\mathrm{A})$ 表示以 A 为元素且仅有有限多个非零元素的 $\mathbf{N} \times \mathbf{N}$ 矩阵所成的伪环。设 $f: \mathrm{A} \to \mathbf{M}_{\infty}(\mathrm{A})$ 是把 $a \in \mathrm{A}$ 映到矩阵 $(b_{ij})$（满足 $b_{00} = a$ 与 $b_{ij} = 0$，当 $(i,j) \neq (0,0)$）的映射。证明 $f^{*}$ 是从 $\mathrm{K}_0(\mathrm{A})$ 到 $\mathrm{K}_0(\mathbf{M}_{\infty}(\mathrm{A}))$ 的同构（利用习题 4 与 7）。

## 解答

**(a)** 若 $A$ 含单位，映射 $(n,a)\mapsto(n,n1_A+a)$ 给出 $\widetilde A\simeq\mathbb Z\times A$，因为单位化的乘法为 $(n,a)(m,b)=(nm,nb+ma+ab)$。增广成为向 $\mathbb Z$ 的投影。由第 3 题，增广在 $K_0$ 中的核天然为通常的 $K_0(A)$。

**(b)** 有 $\varepsilon_B\widetilde f=\varepsilon_A$，所以由函子性，$\widetilde f^*$ 将一个增广核映到另一个增广核。由此得到所定义的 $f^*$；这些限制保持恒等和复合。

**(c)** 记 $I=\ker f$，构造含单位的双环
$$
D=\widetilde A\times_{\widetilde B}\widetilde A
$$
及投影 $p_1,p_2$。$p_2$ 由对角映射分裂，其核是嵌在第一坐标中的 $I$。因而 $\widetilde I$ 正是拉回 $D\times_{\widetilde A}\mathbb Z$，其中 $\mathbb Z\to\widetilde A$ 是标量嵌入。对这个拉回应用第 8 题 (g) 的分裂情形，得
$$
K_0(I)\ \simeq\ \ker\!\left(p_2^*:K_0(D)\to K_0(\widetilde A)\right).
$$
确实，对 $x$ 在右侧的核中，$(x,0)$ 唯一来自 $K_0(\widetilde I)$，而其 $\mathbb Z$ 坐标为零恰说明来自增广核。在此识别下，$i^*$ 由 $p_1^*$ 给出。

若 $z\in K_0(A)$ 且 $f^*z=0$，则对第一个双环拉回应用第 8 题 (g)，有 $x\in K_0(D)$ 使 $(p_1^*x,p_2^*x)=(z,0)$。于是 $z=i^*([x])$，其中 $[x]$ 表示上述 $K_0(I)$ 的对应元，证明正合。反向包含直接来自 $fi=0$。若 $f$ 有伪环截面，则 $\widetilde f$ 有环截面，因而 $(p_1^*,p_2^*)$ 在 $K_0(D)$ 上单射，由上式 $i^*$ 单射。同时 $f^*s^*=1$，故 $f^*$ 满射。

**(d)** 有向极限与加单位相容，可以从单位化的有序对公式逐项验证，也可由单位化的泛性质得到。增广有天然截面，故 $K_0(\widetilde A)=K_0(\mathbb Z)\oplus K_0(A)$ 是与映射相容的分解。第 7 题应用于单位化后在增广核上即给出伪环情形。对第 8 题的拉回，存在天然同构
$$
\widetilde{A\times_C B}\simeq\widetilde A\times_{\widetilde C}\widetilde B,
$$
因为拉回条件使两坐标的整数部分相等。应用该题于右侧，拼接结论适用于这些单位化上的模，$K_0$ 正合列则限制到增广核。具体地，整数部分上的差映射为 $(m,n)\mapsto m-n$，两个来源的公共整数部分由对角补上，故可独立取增广核，且有截面时的单射、满射也随之保持。

**(e)** 先取有限矩阵。$\widetilde{M_n(A)}$ 可写作拉回 $M_n(\widetilde A)\times_{M_n(\mathbb Z)}\mathbb Z$，其中第二个映射为 $k\mapsto k I_n$。第一个映射逐系数增广，并有由整数系数给出的分裂。按与 (c) 中相同的论证，这个拉回的增广核同构于 $K_0(M_n(\widetilde A))\to K_0(M_n(\mathbb Z))$ 的核。由 Morita 等价及其与系数变换的相容性，该核同构于 $K_0(A)$。

给定角嵌入 $a\mapsto aE_{00}$，单位化后再送入 $M_n(\widetilde A)$，其公式为
$$
(n_0,a)\longmapsto\operatorname{diag}((n_0,a),\,n_0,\ldots,n_0).
$$
将此基变换与矩阵环到系数环的 Morita 等价复合，则在 $K_0$ 上是恒等映射加上 $n-1$ 份“先增广再标量嵌入”的映射。这可用 Morita 等价中的第一行来计算：右侧通过该对角映射作用时，第一坐标按原系数作用，其他坐标只按增广后的整数作用，张量积因而分成这些直和项。在增广核上后 $n-1$ 项均为零。故指定的角嵌入 $K_0(A)\to K_0(M_n(A))$ 是同构。最后，$M_\infty(A)$ 是按左上角嵌入的 $M_n(A)$ 的有向极限，这些角嵌入互相相容。利用 (d) 即得所求同构。

---

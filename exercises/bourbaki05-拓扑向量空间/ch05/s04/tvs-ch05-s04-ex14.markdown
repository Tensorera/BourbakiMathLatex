## 题面

设 E 是一个复希尔伯特空间，T 是 E 的一个 Hilbert-Schmidt 自同态。a) 设 R 与 L 是正 Hilbert-Schmidt 自同态，满足 $R^{2} = T^{*}T$ 与 $L^{2} = TT^{*}$（V, p. 57, cor. 3）；令 $R = \text{abs}(T)$，并称之为 T 的「绝对值」（cf. V, p. 75, exerc. 4）；我们有 $L = \text{abs}(T^{*})$。证明 $\text{Ker}(T) = \text{Ker}(R)$ 且 $\overline{L(\text{E})} = \overline{T(\text{E})}$。存在唯一的等距 V，它从 $R(\text{E})$ 到 $T(\text{E})$ 上，使得 T = VR；若把 V 连续地延拓到 $\overline{R(\text{E})}$，再延拓为一个算子 $U \in \mathcal{L}(\text{E})$（通过在 $R(\text{E})$ 的正交补上取 U.x = 0），则我们仍有 T = UR（T 的极分解）。于是 $R = U^{*}T = U^{*}UR = RU^{*}U$ 且 $L = URU^{*}$、$T = LU^{*}$。若 T 属于 $\mathcal{L}^{1}(\text{E})$，则 $R = \text{abs}(T)$ 亦然，且 T 是两个 Hilbert-Schmidt 自同态的乘积。

**b)** 若 $T$ 属于 $\mathcal{L}^1 (\mathrm{E})$，证明 $\operatorname {Tr}(\operatorname {abs}(T)) = \sup (\sum_i |\langle a_i | T.b_i\rangle |)$，其中在右端，$(a_{i})$ 与 $(b_{i})$ 取遍 E 的标准正交基组成的集（利用 $T$ 的极分解）。证明：若置 $\| T\| _1 = \operatorname {Tr}(\operatorname {abs}(T))$，则 $\| T\| _1$ 是空间 $\mathcal{L}^1 (\mathrm{E})$ 上的一个范数，使得 $\| T\| _2\leqslant \| T\| _1$。

**c)** 反之，若 $T \in \mathcal{L}(\mathrm{E})$ 使得对每一对 $((a_i), (b_i))$（$\mathbf{E}$ 的标准正交基的），和式 $\sum_{i} |\langle a_i | T \cdot b_i \rangle|$ 都有限，则 $T \in \mathcal{L}^1(\mathrm{E})$（首先注意 $T$ 是一个 Hilbert-Schmidt 自同态，然后利用 $T$ 的极分解）。

**d)** 设 $(\bar{T}_{\nu})$ 是 Hilbert-Schmidt 自同态（相应地 $\mathcal{L}^1 (\mathrm{E})$ 的元素）的一个序列，使得对 E 的每对点 $x,y$，序列 $(\langle x|T_{\nu}.y\rangle)$ 收敛于 $\langle x|T.y\rangle$，其中 $T$ 是一个从 E 到其自身的线性映射；此外，假设范数序列 $\| T_{\nu}\| _2$（相应地 $\| T_{\nu}\| _1$）有界。证明 $T$ 是一个 Hilbert-Schmidt 自同态（相应地 $\mathcal{L}^1 (\mathrm{E})$ 的一个元素）（利用 $b$ ) 与 $c$ )）。

**e)** 由 $d$ ) 推出：空间 $\mathcal{L}^1 (\mathrm{E})$ 对范数 $\| T\| _1$ 是一个 Banach 空间。

**f)** 为使一个自同态 $T \in \mathcal{L}(\mathrm{E})$ 属于 $\mathcal{L}^1(\mathrm{E})$，必要且充分的是：对至少一个标准正交基 $(e_i)$（$\mathrm{E}$ 的），和式 $\sum_{i} \| T.e_i\|$ 有限（沿用 $a$ ) 的记号，注意 $|\langle e_i|R.e_i\rangle| \leqslant \| T.e_i\|$）。

**g)** 在空间 $\ell_{\mathbf{C}}^2$ 中，令 $(e_n)$ 为典范标准正交基，并令 $a = \sum_{n=0}^{\infty} \frac{1}{n+1} e_n$；

若 $\mathrm{F}$ 是一维子空间 $\mathbf{C}.a$，则正交投影算子 $p_{\mathrm{F}}$ 有有限迹，但级数 $\sum_{n}\| p_{\mathrm{F}}\cdot e_n\|$ 不收敛。

## 解答

---

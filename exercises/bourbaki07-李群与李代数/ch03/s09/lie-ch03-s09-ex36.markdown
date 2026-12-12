## 题面

**第 36 题**

在 $\mathbf{SL}(2, \mathbf{R})$ 中，能写成 $(a, b)$ 形式的元素（其中 $a, b$ 属于 $\mathbf{SL}(2, \mathbf{R})$）正是满足 $\neq -1$ 的元素。

## 解答

固定 $g$。要使 $g$ 为交换子，只须找 $b\in\mathrm{SL}_2(\mathbb R)$，使 $gb$ 与 $b$ 在 $\mathrm{SL}_2(\mathbb R)$ 中共轭；若 $gb=aba^{-1}$，则 $g=aba^{-1}b^{-1}$。若 $b$ 与 $gb$ 有相同迹 $T$ 且 $|T|>2$，它们都有两个不同实特征值，因而在 $\mathrm{GL}_2(\mathbb R)$ 中共轭。用 $b$ 的中心化子（在其特征基中为可逆对角矩阵）调整共轭矩阵的行列式符号，再作正标量归一化，便可在 $\mathrm{SL}_2(\mathbb R)$ 中共轭。

以下按 $g$ 的实标准形求行列式为 $1$ 且 $\operatorname{tr}(gb)=\operatorname{tr}b=T$ 的 $b$；对 $g$ 作 $\mathrm{GL}_2(\mathbb R)$ 共轭不改变题意。
- 若 $g=I$，取任一双曲矩阵即可。若 $g=\operatorname{diag}(\lambda,\lambda^{-1})$ 且 $\lambda\ne\pm1$，取 $b_{11}=s,b_{22}=\lambda s,b_{12}=1,b_{21}=\lambda s^2-1$，则 $T=(1+\lambda)s$ 可任意大。
- 若 $g=\begin{pmatrix}\varepsilon&a\\0&\varepsilon\end{pmatrix}$，$a\ne0$，迹约束为 $a b_{21}=(1-\varepsilon)T$。当 $\varepsilon=1$ 取 $b=\operatorname{diag}(s,s^{-1})$，$s>1$。当 $\varepsilon=-1$，先定 $T>2$，取 $b_{21}=2T/a,b_{11}=0,b_{22}=T,b_{12}=-1/b_{21}$。
- 若 $g=\begin{pmatrix}c&-s\\s&c\end{pmatrix}$，$s\ne0$，取 $T>2$、$b_{11}=b_{22}=T/2$，并令 $b_{12}-b_{21}=(1-c)T/s$、$b_{12}b_{21}=T^2/4-1$。给定差与正的积总可由两个实数实现，所以这些条件可满足。

最后，若 $g=-I$，则共轭条件给 $\operatorname{tr}b=0$，从而 $b^2=-I$。与 $b$ 反交换的可逆实矩阵在把 $b$ 视为乘 $i$ 的复坐标中是复反线性的，其实行列式为负，不可能是 $a\in\mathrm{SL}_2(\mathbb R)$。所以恰排除 $-I$。

---

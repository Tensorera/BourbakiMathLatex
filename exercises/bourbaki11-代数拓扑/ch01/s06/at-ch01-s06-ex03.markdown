## 题面

**(3)** 设 A 为数平面 $\mathbf{R}^2$ 的闭子集，且同胚于 $\mathbf{R}$ 。

**a)** 证明存在同胚 $g \colon \mathbf{R}^3 \to \mathbf{R}^3$ ，使得对每个 $t \in \mathbf{R}$ ，集合 $g(\mathrm{A} \times \{0\}) \cap (\mathbf{R}^2 \times \{t\})$ 缩为单个元素。

**b)** 证明存在同胚 $h: \mathbf{R}^{3} \to \mathbf{R}^{3}$ ，它把 $A \times \{0\}$ 映为直线 $D = \{(0,0)\} \times \mathbf{R}$ 。

**c)** 证明 $\mathbf{R}^{3} - D$ 不是单连通的。

**d)** 证明 $\mathbf{R}^{2} - A$ 不连通。

## 解答

取同胚 $t\mapsto a(t)$ 从 $\mathbf R$ 到 $A$。

**a)** 逆映射 $A\to\mathbf R$ 连续。$A$ 在正规空间 $\mathbf R^2$ 中闭，以 Tietze 延拓定理取其连续实值延拓 $u$。令 $g(x,t)=(x,t+u(x))$，逆为减去 $u(x)$，且 $g(A\times\{0\})=\{(a(t),t):t\in\mathbf R\}$，故每个水平面交一点。

**b)** 再作同胚 $(x,t)\mapsto(x-a(t),t)$，把所得图像拉直为 $D$。

**c)** $\mathbf R^3\setminus D=(\mathbf R^2\setminus\{0\})\times\mathbf R$ 有圆周作为收缩核。拉回圆周非平凡覆叠即得非平凡覆叠。

**d)** 在 $\mathbf R^3\setminus(A\times\{0\})$ 中，令
$$
U_\pm=\{(x,t):\ \pm t>0\ \text{或}\ x\notin A\}.
$$
它们为开覆盖。各通过线性改变 $t$ 形变收缩到水平面 $t=\pm1$，故单连通。其交是 $(\mathbf R^2\setminus A)\times\mathbf R$。若平面余集连通，本节命题 6 会使两集之并单连通，与 (b)、(c) 矛盾。

---

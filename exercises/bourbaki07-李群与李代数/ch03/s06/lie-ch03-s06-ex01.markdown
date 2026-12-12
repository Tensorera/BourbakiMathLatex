## 题面

**第 1 题**

令 D 为 $\mathbf{SL}(2,\mathbf{C})$ 中形如 $\begin{pmatrix}a & b \\ 0 & a^{-1}\end{pmatrix}$ 的元素集合, 其中 a > 0 且 $b \in C$. 证明 D 是 $\mathbf{SL}(2,\mathbf{C})$ 的底层实李群的李子群, 并且映射 $(u,d) \mapsto ud$ 从 $\mathbf{SU}(2,\mathbf{C}) \times \mathbf{D}$ 到 $\mathbf{SL}(2,\mathbf{C})$ 是实解析流形的同构. 由此以及 §3 练习 7 (c) 推出 $\mathbf{SL}(2,\mathbf{C})$ 是单连通的.

## 解答

上三角、$a>0$、对角元为 $a,a^{-1}$ 的形式在乘法和求逆下保持；参数 $(a,b)\in\mathbb R_{>0}\times\mathbb C$ 给出实解析嵌入子流形，故 $D$ 是实李子群。

给定 $s\in\mathrm{SL}(2,\mathbb C)$，取其首列 $z$，置 $a=\|z\|>0$，$v=z/a$。若 $v=(v_1,v_2)^t$，令 $u$ 的两列为 $v$ 和 $(-\bar v_2,\bar v_1)^t$，则 $u\in\mathrm{SU}(2)$。$d=u^{-1}s$ 的首列为 $(a,0)^t$，故它是 $D$ 的元素。反向在 $s=ud$ 中，$a$ 必为首列范数，$u$ 首列必须为 $v$，且 $\mathrm{SU}(2)$ 的第二列由第一列唯一确定，所以分解唯一。所有取逆步骤都由实解析公式给出（正平方根在正半轴解析），故乘法映射是解析同构。$D\simeq\mathbb R^3$（用 $\log a,b$ 作参数），而 $\mathrm{SU}(2)\simeq S^3$ 单连通，故 $\mathrm{SL}(2,\mathbb C)$ 单连通。

---

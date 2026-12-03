## 题面

设 $\mathrm{G} = \mathbf{SL}(2, \mathbf{R})$ 。用 N 与 P 表示子群

$$
\mathrm{N} = \Big \{\left( \begin{array}{c c} 1 & t \\ 0 & 1 \end{array} \right) | t \in \mathbf {R} \Big \}, \qquad \mathrm{P} = \Big \{\left( \begin{array}{c c} a & t \\ 0 & a ^ {- 1} \end{array} \right) | a \in \mathbf {R} _ {*}, t \in \mathbf {R} \Big \}
$$

（G 的子群）。设 $\pi$ 为 G 在复希尔伯特空间 E 中的酉表示。假设存在 $x \in \mathrm{E}$ ，使得 $\pi(n)x = x$ 对所有 $n \in \mathrm{N}$ 成立。

**a)** 齐性空间 $\mathbf{SL}(2, \mathbf{R}) / \mathrm{N}$ 与 $\mathbf{R}^2 - \{0\}$ 通过映射 $g \mapsto ge_1$ 等同，其中 $e_1$ 是 $\mathbf{R}^2$ 的典范基的第一个向量；齐性空间 $\mathbf{SL}(2, \mathbf{R}) / \mathrm{P}$ 与子空间 $(\mathbf{R} - \{0\}) \times \{0\}$ （$\mathbf{SL}(2, \mathbf{R}) / \mathrm{N}$ 的）等同。

**b)** G 上的每个连续函数 $f$ ，若满足 $f(ngn') = f(g)$ （对所有 $(n, n') \in \mathrm{N}^2$ ），则满足 $f(pgp') = f(g)$ （对所有 $(p, p') \in \mathrm{P}^2$ ）。（把 $f$ 解释为连续函数 $\varphi$ （在 $\mathbf{R}^2 - \{0\}$ 上、在 N 的自然作用下不变），并验证它在 $\mathbf{SL}(2, \mathbf{R}) / \mathrm{P}$ 上是常数。）

**c)** 有 $\pi(g)x = x$ 对所有 $g \in G$ 成立。

## 解答

**(a)** $SL_2(\mathbb R)$ 在非零向量上作用传递，$e_1$ 的稳定子恰为 $N$，故第一列给出 $G/N\simeq\mathbb R^2\setminus\{0\}$（可用在每个非零坐标上选择第二列的局部连续截面验证是同胚）。$P$ 稳定的是直线 $\mathbb R e_1$，因此 $G/P$ 实为射影直线。题给的非零横轴在 $G/N$ 中是自然投影 $G/N\to G/P$ 上参考直线的**纤维** $P/N$，并不是整个 $G/P$。

**(b)** 把一个右 $N$-不变函数写成 $\phi(x,y)$。左 $N$-不变意味着 $\phi(x+ty,y)=\phi(x,y)$，所以对 $y\ne0$，$\phi$ 只依赖于 $y$。由连续性，让 $y\to0$ 并取固定 $x\ne0$，可见它在非零横轴上取同一个值。故 $f$ 在 $P$ 上常值，这是下一问所需的结论。题面声称任意此类函数都双侧 $P$-不变，字面为假：取 $f(g)=g_{21}$，双侧 $N$-不变，但左乘 $\operatorname{diag}(a,a^{-1})$ 使这个值乘以 $a^{-1}$。

**(c)** 若 $x$ 被 $N$ 固定，$\langle x,\pi(g)x\rangle$ 是双侧 $N$-不变的。由 (b) 在 $P$ 上恒等于 $\|x\|^2$，所以第 1 题说明 $x$ 被 $P$ 固定。现在其矩阵系数确实是双侧 $P$-不变的。用 (b) 的坐标描述，左乘 $\operatorname{diag}(a,a^{-1})$ 可把任意非零 $y$ 缩到趋于零，而不改系数。相应的 $\phi(\cdot,y/a)$ 可取第一坐标为 $1$，由在 $(1,0)$ 处连续，系数在所有非零 $y$ 时也等于 $\|x\|^2$。故整个系数常值，再由第 1 题知 $x$ 被 $G$ 固定。

---

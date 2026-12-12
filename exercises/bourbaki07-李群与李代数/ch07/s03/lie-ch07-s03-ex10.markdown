## 题面

**第 10 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是李代数，r 是其根基，n 是其最大幂零理想，a 是其一个 Levi 子代数。

**a)** 置 $\mathfrak{g}' = \mathfrak{n} + \mathcal{D}\mathfrak{g}$ 。证明 $\mathfrak{g}' = \mathfrak{n} \oplus \mathfrak{a}$ 。（利用 $[\mathfrak{g}, \mathfrak{r}]$ 含于 $\mathfrak{n}$ 这一事实。）若 $\mathfrak{g} \neq 0$ ，则 $\mathfrak{g}' \neq 0$ 。

**b)** 假设 k 代数闭。设 $(\mathrm{V}_{i})_{i\in\mathrm{I}}$ 是 g-模 g（取伴随表示）的 Jordan-Hölder 序列的商。若 $x\in r$ ，证明 $x_{V_{i}}$ 是位似，且 $x_{V_{i}}=0$ 对一切 i 成立当且仅当 x 属于 n。推出元素 $y\in g$ 属于 $g'$ 当且仅当 $\operatorname{Tr}(y_{\mathrm{V}_{i}})=0$ 对一切 $i\in I$ 成立。

**c)** 用 N 表示 g 中由使 ad x 幂零的元素 x 生成的向量子空间。证明 N 是 g 的子代数（利用 N 在 $\operatorname{Aut}_{e}(\mathfrak{g})$ 下稳定这一事实）。利用 b) 证明 $N \subset g'$ 。

$d$ ) 设 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的嘉当子代数。假设存在子集 $R$ （$\mathfrak{h}^*$ 中的），使得

$$
\mathfrak {g} = \mathfrak {h} \oplus \bigoplus_ {\alpha \in R} \mathfrak {g} ^ {\alpha} (\mathfrak {h}),
$$

这一假定特别在 k 代数闭时满足。证明 N 此时包含诸 $\mathfrak{g}^{\alpha}(\mathfrak{h})$ 、Dh 与 n；推出 N 包含 $g'$ ，故 $N = g'$ 。

**e)** 若 $k$ 代数闭且 $\mathfrak{g} \neq 0$ ，则 $\mathfrak{g}$ 含有元素 $x \neq 0$ 使得 $\operatorname{ad} x$ 幂零。（事实上，此时有 $\mathfrak{g}' \neq 0$ 。）

## 解答

**(a)** Levi 分解给 $\mathfrak g=\mathfrak a\oplus\mathfrak r$。因为 $[\mathfrak a,\mathfrak a]=\mathfrak a$，且其余括号位于 $[\mathfrak g,\mathfrak r]\subseteq\mathfrak n$，有 $\mathfrak g'=\mathfrak n\oplus\mathfrak a$。如果 $\mathfrak g'=0$，则 $\mathfrak a=0$，同时 $\mathfrak g$ 交换（其导出代数为零）。这时 $\mathfrak n=\mathfrak g$，故 $\mathfrak g=0$。

**(b)** 代数闭域上，根基在每个简单模上作用为标量（第一章 §6 第 13 题）。对 $x\in\mathfrak r$，这些标量全零当且仅当 $\operatorname{ad}_{\mathfrak g}x$ 幂零，因为可沿组成列取分块三角矩阵。根基中的这类元素恰为 $\mathfrak n$（第一章 §5 定理 1 推论 7）。对 $y=a+x$（$a\in\mathfrak a,\ x\in\mathfrak r$），因 $\mathfrak a$ 等于自己的导出代数，$a$ 在任一有限维模上的迹为零。所以各 $y_{V_i}$ 的迹全为零恰等价于各 $x_{V_i}$ 的标量全为零（特征零）。这恰是 $y\in\mathfrak a+\mathfrak n=\mathfrak g'$。

**(c)** 伴随幂零的元素由自同构保持，其线性张成 $N$ 因而保持于所有初等自同构。对这种元素 $x$ 和任一 $y\in N$，多项式 $\exp(t\operatorname{ad}x)y$ 对所有 $t$ 在 $N$ 中，故一次项 $[x,y]$ 也在 $N$ 中。由线性性，$N$ 是子代数。将一个伴随幂零的元素扩到代数闭包，仍伴随幂零，各次商的迹为零，由（b）其像在 $\mathfrak a_{\bar k}+\mathfrak n(\mathfrak g_{\bar k})$ 中。它在 $\mathfrak r$ 上的 Levi 分量 $x_r$ 因而扩域后有幂零伴随，故本身也如此，且 $x_r\in\mathfrak n$。因此原元素在 $\mathfrak g'$，得 $N\subseteq\mathfrak g'$。

**(d)** 每个非零广义权 $\alpha$ 中的元素伴随幂零，因为其括号把权 $\mu$ 移至 $\mu+\alpha$，足够多次即离开有限权集。所以各 $\mathfrak g^\alpha(\mathfrak h)\subseteq N$。$\mathcal D\mathfrak h$ 的元素也伴随幂零：在 $\mathfrak h$ 上由幂零性，在每个权空间上由 $\alpha|_{\mathcal D\mathfrak h}=0$。$\mathfrak n$ 中元素在 $\mathfrak g$ 上的伴随作用当然幂零。由给定分解，$[\mathfrak g,\mathfrak g]$ 由 $[\mathfrak h,\mathfrak h]$、与各权空间的括号和权空间之间的括号生成。第一种已在 $N$，第二种在相应权空间内，第三种也在 $N$ 因为它是子代数。于是 $\mathfrak g'=\mathfrak n+\mathcal D\mathfrak g\subseteq N$，故相等。

**(e)** 代数闭时权分解存在，故由（a）、（d），非零 $\mathfrak g$ 有非零 $N$。这就意味着其生成集合中至少有一个非零的伴随幂零元素。

---

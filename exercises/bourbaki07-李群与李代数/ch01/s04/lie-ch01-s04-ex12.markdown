## 题面

**第 12 题**

第 4 节的约定除非另有说明均有效。

令$\mathfrak{g}$为李代数，$\mathcal{C}^{\infty}\mathfrak{g}$为各个$\mathcal{C}^p\mathfrak{g}$的交。

**(a)** 李代数$\mathfrak{g} / \mathcal{C}^{\infty}\mathfrak{g}$是幂零的。

**(b)** 证明存在幂零子代数$\mathfrak{h}$，它是$\mathfrak{g}$的子代数，满足$\mathfrak{g} = \mathfrak{h} + \mathcal{C}^{\infty}\mathfrak{g}$。（对$\dim \mathfrak{g}$作归纳。假设$\mathfrak{g}$不是幂零的。取$x\in \mathfrak{g}$，使得$\mathbf{I} = \bigcap_{k}\left(\mathrm{(ad}x)^{k}(\mathfrak{g})\neq \{0\}\right)$。令$\mathfrak{n}$为$(\mathrm{ad}x)^k$的核的并。证明这是$\mathfrak{g}$的子代数，且$\mathfrak{g}$是$\mathbf{I}$与$\mathfrak{n}$的直和。由归纳假设，$\mathfrak{n}$是$\mathcal{C}^{\infty}\mathfrak{n}$与幂零子代数$\mathfrak{h}$之和。最后，$\mathcal{C}^{\infty}\mathfrak{n}\subset \mathcal{C}^{\infty}\mathfrak{g}$且$\mathbf{I}\subset \mathcal{C}^{\infty}\mathfrak{g}$。

**(c)** 验证下列乘法表定义了一个 5 维（可解）李代数 g：

$$
\left[ x _ {1}, x _ {2} \right] = x _ {5}, \quad \left[ x _ {1}, x _ {3} \right] = x _ {3}, \quad \left[ x _ {1}, x _ {4} \right] = - x _ {4}, \quad \left[ x _ {3}, x _ {4} \right] = x _ {5}
$$

且其他$[x_i, x_j]$均为零。证明对于此李代数

$$
\mathcal {C} ^ {\infty} \mathfrak {g} = \mathrm{K} x _ {3} + \mathrm{K} x _ {4} + \mathrm{K} x _ {5}
$$

但$\mathcal{C}^{\infty}\mathfrak{g}$在$\mathfrak{g}$中不存在补子代数。

## 解答

**(a)** 有限维使下降列 $\mathcal C^k\mathfrak g$ 在有限步稳定，所以商在该步的下中心列为零。

**(b)** 对维数归纳，若 $\mathfrak g$ 幂零，取 $\mathfrak h=\mathfrak g$。否则 Engel 定理给出 $x$ 使 $D=\operatorname{ad}x$ 非幂零。Fitting 分解给 $\mathfrak g=I\oplus\mathfrak n$，其中 $I=\bigcap_k\operatorname{im}D^k\ne0,\ \mathfrak n=\bigcup_k\ker D^k$。$D$ 是导子，Leibniz 二项展开表明两向量分别被 $D^r,D^s$ 消去时，其括号被 $D^{r+s}$ 消去，故 $\mathfrak n$ 是子代数。因为 $\operatorname{im}D^k\subseteq\mathcal C^{k+1}\mathfrak g$，有 $I\subseteq\mathcal C^\infty\mathfrak g$。对真子代数 $\mathfrak n$ 应用归纳，得 $\mathfrak n=\mathfrak h+\mathcal C^\infty\mathfrak n$，而 $\mathcal C^\infty\mathfrak n\subseteq\mathcal C^\infty\mathfrak g$，故结论成立。

**(c)** 由 $x_2,x_3,x_4,x_5$ 张成的空间是三维 Heisenberg 代数与 $Kx_2$ 的直和。题中 $x_1$ 的作用是其导子：在唯一非零基本括号 $[x_3,x_4]=x_5$ 上，两个本征值 $1,-1$ 抵消，而 $x_2\mapsto x_5$ 保持所有零关系。故表定义了可解半直积。导出理想为 $L=\langle x_3,x_4,x_5\rangle$，且 $[\mathfrak g,L]=L$，所以 $L=\mathcal C^\infty\mathfrak g$。

若有补子代数，则其中有 $x_1+a,x_2+b$（$a,b\in L$）的一对提升，二者须对易，因为商为交换且补子与 $L$ 交零。考察其括号的 $x_3,x_4$ 分量，得 $b$ 无这两分量，于是 $b\in Kx_5$。但这时整个括号为 $x_5\ne0$，矛盾。

---

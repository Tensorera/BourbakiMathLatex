## 题面

**第 5 题** ¶

第 7 节的约定除非另有说明均有效。

设 K 为特征 p > 0 的域，g 为 K 上有限维 n 李代数，U 为 g 的包络代数。

**(a)** $p$ -多项式（$\mathbf{K}$ 上、一个不定元的）是指 $\mathrm{K}[\mathrm{X}]$ 中仅有的 $\neq 0$ 项都是 $p$ 的方幂次数的多项式。 证明对每个多项式 $f(\mathbf{X}) \neq 0$（在 $\mathrm{K}[\mathrm{X}]$ 中），存在 $g(\mathbf{X}) \in \mathrm{K}[\mathbf{X}]$ ，使 $f(\mathbf{X})g(\mathbf{X})$ 是 $p$ -多项式（考察诸 $\mathbf{X}^{p_k}$ 被 $f(\mathbf{X})$ 作欧几里得除法所得的余式）。

**(b)** 证明对每个元素 $z \in \mathfrak{g}$，存在非零多项式 $f(\mathbf{X}) \in \mathbf{K}[\mathbf{X}]$，使 $f(z)$ 属于 U 的中心 C。（考察自同态 ad $z$ 的最小多项式，对此多项式应用 (a)，并利用第 1 节练习 19 的公式 (1)。）

**(c)** 设 $(e_i)_{1\leqslant i\leqslant n}$ 为 $\mathfrak{g}$ 的基。对每个 $i$，设 $f_{i}\neq 0$ 为 $\mathrm{K}[\mathrm{X}]$ 中使 $f_{i}(e_{i})\in \mathrm{C}$ 的多项式；设 $d_{i}$ 为其次数，$\mathrm{L}$ 为 $\mathrm{U}$ 中由诸 $y_{i} = f_{i}(e_{i})$ 生成的双边理想。证明模 $\mathrm{L}$ 的、元素 $e_1^{\alpha_1}\ldots e_n^{\alpha_n}$（其中 $0\leqslant \alpha_{i} < d_{i}$）的类构成 $\mathrm{U / L}$ 的基。

**(d)** 证明 $\mathfrak{g}$ 容许有限维忠实的线性表示（选取诸 $f_{i}$，使 $d_{i} > 1$ 对一切 $i$ 成立）。

**(e)** 证明若 $g \neq \{0\}$，则存在 g 的非半单有限维线性表示。（设诸 $f_{t}$ 的次数为 $d_{t} > 1$，在 L 的定义中把诸 $f_{t}$ 换成 $f_{t}^{2}$，并注意此时 U/L 的中心中存在 $\neq 0$ 的幂零元素，因而 U/L 不是半单的。）

## 解答

**(a)** 在有限维向量空间 $K[X]/(f)$ 中，$X,X^p,X^{p^2},\ldots$ 的像线性相关。取一个非平凡有限关系，则对应的非零 $p$-多项式被 $f$ 整除。

**(b)** 对 $\operatorname{ad}z$ 的最小多项式用（a），得一个非零 $p$-多项式 $h(X)=\sum a_j X^{p^j}$，使 $h(\operatorname{ad}z)=0$ 在 $\mathfrak g$ 上成立。在 $U$ 中有 $\operatorname{ad}(z^{p^j})=(\operatorname{ad}z)^{p^j}$，故 $h(z)$ 与 $\mathfrak g$ 的所有元素交换。$U$ 由它们及 $1$ 生成，所以 $h(z)\in C$。

**(c)** 若某个 $f_i$ 为非零常数，则 $L=U$，所列基为空，结论成立。否则把各 $f_i$ 归为首一。对每组整数 $\alpha_i\ge0$，写 $\alpha_i=\beta_i+d_i\gamma_i$，其中 $0\le\beta_i<d_i$。则
$$
T_\alpha=e_1^{\beta_1}\cdots e_n^{\beta_n}\prod_i y_i^{\gamma_i}
$$
在 PBW 滤过上的首符号恰为 $e_1^{\alpha_1}\cdots e_n^{\alpha_n}$ 的符号。按总次数比较首符号，得所有 $T_\alpha$ 为 $U$ 的基。因为 $y_i$ 中心，乘以 $y_i$ 就把相应的 $\gamma_i$ 增加一。故 $L$ 由 $\gamma\ne0$ 的项张成，商基正是题给单项式。

**(d)** 在（b）所得多项式上取足够高次的幂，可使次数均大于 $1$，同时取值仍中心。于是（c）表明商 $U/L$ 有限维，且 $\mathfrak g$ 在其中嵌入，因为 $e_i$ 都是所列基中的不同成员。商环的左正则作用忠实（将左乘算子作用于 $1$），限制至 $\mathfrak g$ 即得所求。

**(e)** 以 $f_i^2$ 定义商 $U/L'$。若 $n>0$，取一个 $i$，由（c）知 $y_i=f_i(e_i)$ 的类非零，因为次数 $d_i<2d_i$，且它的平方为零。若商的左正则模作为 $\mathfrak g$-模半单，则也作为 $U$-模半单。在每个简单分量上，此中央幂零元必须作用为零（与作用对易，而非零的简单模自同态可逆）。这会使它在正则模上作用为零，与其元素非零矛盾。因此该有限维表示非半单。

---

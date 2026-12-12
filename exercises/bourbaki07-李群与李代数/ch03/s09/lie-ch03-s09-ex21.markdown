## 题面

**第 21 题** ¶

(a) 设 G 是满足下列性质的单连通可解实李群：(α) L(G) 为 n 维，并具有一个 n - 1 维交换理想，该理想对应于 G 的子群 A；(β) G 的中心中存在一个不属于 A 的元素 σ。证明存在元素 $x$，属于 $\mathrm{L}(\mathbf{G})$，使 $\exp x = \sigma$。证明 $\mathrm{L}(\mathbf{G})$ 是一个交换理想与一个具有如下基的理想的乘积：

$$
(x, a _ {1}, b _ {1}, \dots , a _ {k}, b _ {k})
$$

其中 $a_1, b_1, \ldots, a_k, b_k$ 属于 $\mathrm{L}(\mathrm{A})$，$[x, a_i] = 2\pi n_i b_i$，$[x, b_i] = -2\pi n_i a_i$（$n_i \in \mathbf{Z} - \{0\}$）对所有 $i$ 成立。将练习 13 (d) 的结果推广到 G。

**(b)** 设 G 是有限维单连通可解实李群。设 D 是 G 的中心的离散子群。存在 L(G) 的一个基 $(x_{1}, x_{2}, \ldots, x_{n})$ 及一个整数 $r \leqslant n$，具有下列性质：(α) G 的每个元素都能唯一写成如下形式：

$$
\left(\exp t _ {1} x _ {1}\right) \dots \left(\exp t _ {n} x _ {n}\right)
$$

其中 $t_1, \ldots, t_n$ 属于 $\mathbf{R}$；$(\beta)x_1, \ldots, x_r$ 两两可交换，且

$$
(\exp x _ {1}, \dots , \exp x _ {r})
$$

是交换群 D 的一个基。（对 G 的维数归纳。设 a 是 L(G) 的极大交换理想，A 是相应的积分子群。于是 A 在 G 中闭，且 DA/A 是 G/A 的中心的离散子群，可以对其应用归纳假设，从而存在 L(G/A) 中的元素 $x_1^*, \ldots, x_m^*$ 及一个整数 $s$。对于 $1 \leqslant i \leqslant s$，设 $\sigma_i$ 是 D 中一个模 A 的类为 exp $x_1^*$ 的元素。逐个使用 (a)，构造代表元 $x_1, \ldots, x_m$，使其成为 $x_1^*, \ldots, x_m^*$ 的代表元，且 exp $x_i = \sigma_i$，以及 $[x_1, x_j] = 0$ 对 $1 \leqslant i, j \leqslant s$ 成立。

**(c)** 由 (b) 推出每个有限维连通可解实李群都同态于空间 $\mathbf{R}^n\times \mathbf{T}^m$（$m,n$ 为 $\geqslant 0$ 的整数）。

## 解答

**(a)** 记 $\mathfrak a=L(A)$。由命题 21，$A$ 是闭的单连通向量群，$G/A$ 是单连通的一维群。选 $y\notin\mathfrak a$，置 $D=\operatorname{ad}y|_{\mathfrak a}$，得到 $G=\mathfrak a\rtimes\mathbb R$，群律为 $(v,t)(w,s)=(v+e^{tD}w,t+s)$。元素 $(v,t)$ 中央当且仅当 $Dv=0$ 且 $e^{tD}=1$。写 $\sigma=(v,t_0)$，则 $t_0\ne0$，而 $x=v+t_0y$ 的指数正是 $\sigma$。算子 $t_0D$ 满足 $e^{t_0D}=1$，故在复域上可对角化，特征值属于 $2\pi i\mathbb Z$：任一非平凡 Jordan 块在取指数时仍非平凡。于是 $\mathfrak a=\ker D\oplus\operatorname{im}D$，前者是中央理想，后者可分解成题给括号的实旋转平面。$L(G)$ 是 $\ker D$ 与 $\mathbb Rx+\operatorname{im}D$ 的直积。

一般指数公式是
$$
\exp(w+ty)=\left(\int_0^1 e^{stD}w\,ds,\ t\right).
$$
中心为 $\ker D\times\{t:e^{tD}=1\}$，其中第二因子在有旋转平面时是非零离散循环群。记 $w_0$ 为 $w$ 在 $\ker D$ 的投影。若 $t\ne0$，$\exp(\mathbb R(w+ty))$ 在任一共同周期 $s$ 上取中央值 $(s w_0/t,s)$，所以在 $w_0=0$ 时包含整个旋转周期子群。这是第 13 题 (d) 中非零旋转分量结论的推广。若有旋转平面，在非零共同周期上积分算子恰好消去 $\operatorname{im}D$，故指数既不单射也不满射。没有旋转平面时 $G$ 交换，指数为同构。

**(b)** 对维数归纳。设 $\mathfrak a$ 是极大交换理想，它包含 $L(G)$ 的中心（否则可加入该中心）。相应的 $A$ 由命题 21 是闭的向量群，$G/A$ 单连通。先证明整个 $Z(G)$ 的像在 $G/A$ 中离散。若 $z\in Z(G)$ 的像充分接近单位元，写 $z=\exp y\,\exp a$，其中 $a\in\mathfrak a$，而 $y$ 在固定补空间内且很小。由 $z$ 的伴随作用在 $\mathfrak a$ 上为恒等，$e^{\operatorname{ad}y}|_{\mathfrak a}=1$，局部取对数即得 $[y,\mathfrak a]=0$。于是 $z=\exp(y+a)$。因为 $(\operatorname{ad}a)^2=0$，$e^{\operatorname{ad}y}=e^{-\operatorname{ad}a}$ 是幺幂算子。取 $y$ 充分小，则 $\operatorname{ad}y$ 的特征值中唯一可能指数为 $1$ 的是 $0$，故 $\operatorname{ad}y$ 幂零。它与 $\operatorname{ad}a$ 交换，故 $\operatorname{ad}(y+a)$ 幂零，且其指数是恒等，只能为零。于是 $y+a\in\mathfrak a$，$z$ 的商像是单位元。

现在将归纳假设施于 $G/A$ 及 $D$ 的像。所得商空间基中，前 $s$ 个向量 $x_i^*$ 互相交换，指数生成商像。对每个 $i\le s$ 取指数的代表元 $\sigma_i\in D$。在 $A$ 与 $x_i^*$ 方向的单参数群的原像中用 (a)，得到提升 $x_i$，满足 $\exp x_i=\sigma_i$。令 $D_i=\operatorname{ad}x_i|_{\mathfrak a}$、$c_{ij}=[x_i,x_j]\in\mathfrak a$。$D_i$ 互相交换，且 $e^{D_i}=1$，故可在复化上同时对角化。由 $e^{\operatorname{ad}x_i}x_j=x_j$，得
$$
\left(\int_0^1 e^{tD_i}\,dt\right)c_{ij}=0.
$$
因此在共同权 $\lambda=(\lambda_i)$ 上，若 $\lambda_i=0$ 或 $\lambda_j=0$，则 $c_{ij,\lambda}=0$。Jacobi 恒等式给出 $\lambda_i c_{jk,\lambda}-\lambda_j c_{ik,\lambda}+\lambda_k c_{ij,\lambda}=0$。对每个非零共同权选一个 $\lambda_{i_0}\ne0$，置 $a_{j,\lambda}=-c_{i_0j,\lambda}/\lambda_{i_0}$；对零权取零。共轭权使用同一 $i_0$，从而得到实向量 $a_j$。Jacobi 恒等式恰好给出 $[x_j+a_j,x_k+a_k]=0$。又 $a_j\in\operatorname{im}D_j$，而 $\int_0^1 e^{tD_j}\,dt$ 在该像上为零，故由 (a) 的指数公式，替换 $x_j$ 为 $x_j+a_j$ 不改变其指数。

将 $D\cap A$ 的对数取一个格基并延伸为 $\mathfrak a$ 的基。格基向量都是中央的，因为 $\log_A$ 与共轭相容。按如下顺序排列全基：上述 $s$ 个提升、格基、其余商基的任意提升、其余 $\mathfrak a$ 的基向量。前两组彼此交换，其指数构成 $D$ 的自由交换基，先投影到商，再取核即可检验生成与独立性。为检查有序指数坐标，先在 $G/A$ 中唯一求出各商坐标，再将中央的格基因子移到末尾，从剩余的 $A$ 元素唯一求出 $\mathfrak a$ 的全部坐标。这也表明坐标及其逆是解析的。

**(c)** 取所给连通可解群的单连通覆盖，把覆盖核作为 (b) 中的 $D$。由于 $\exp x_i$ 对 $i\le r$ 中央，乘它恰好将第 $i$ 个有序指数坐标平移一单位。坐标因而在商上给出到 $\mathbb T^{r}\times\mathbb R^{n-r}$ 的微分同胚。题面的“同态”在这里应为“同胚”，结论是关于空间的。

---

## 题面

¶ 设 G 是一个 p-群（1，p.～72，定义 9）。我们令 $d(\mathbf{G}) = \dim_{\mathbf{F}_{p}} \mathrm{H}^{1}(\mathbf{G}, \mathbf{F}_{p})$ 和 $r(\mathbf{G}) = \dim_{\mathbf{F}_{p}} \mathrm{H}^{2}(\mathbf{G}, \mathbf{F}_{p})$ （参见练习 15）。

a) 证明 $d(\mathbf{G})$ 是 $\mathbf{G}$ 的生成元的最小数目（证明 $\mathrm{H}^1 (\mathbf{G},\mathbf{F}_p)$ 同构于 $\mathbf{G} / \mathbf{G}^p\mathbf{D}(\mathbf{G})$ 的对偶，并利用 I，第 140 页，练习 32）。

b) 如果 Card (G) = $p^n$ ，证明有 $d(\mathbf{G}) \leqslant n$ 和 $r(\mathbf{G}) \leqslant \frac{1}{2} n(n + 1)$ （通过对 $n$ 进行归纳证明，存在 G 的一个表示，具有 $n$ 个生成元和 $\frac{1}{2} n(n + 1)$ 个关系）。如果 $\mathbf{G} = (\mathbf{Z}/p\mathbf{Z})^n$ ，证明有 $d(\mathbf{G}) = n$ 和 $r(\mathbf{G}) = \frac{1}{2} n(n + 1)$ 。

c) 如果 G 是非平凡的，证明不等式 $r(\mathbf{G}) > \frac{1}{4}(d(\mathbf{G}))^{2}$ (“Golod-Shafarevich定理”：使用第182页练习15，以及VIII章第8节练习22)。

$d)$ 证明以下命题成立： $r(\mathbf{G}) - d(\mathbf{G}) = \dim_{\mathbf{F}_p}(\mathbf{H}^3 (\mathbf{G},\mathbf{Z})\otimes_{\mathbf{Z}}\mathbf{F}_p).$

## 解答

写 $k=\mathbb F_p$。

**(a)** 平凡系数的一上同调是 $\operatorname{Hom}(G,(k,+))$，因此是初等阿贝尔群 $G/G^p[G,G]$ 的 $k$-线性对偶。对有限 $p$-群，每个极大真子群均正规且指数 $p$，所以都含 $G^p[G,G]$。若一族元素在这个商中生成却不生成 $G$，其生成的真子群将包含在某个极大真子群中，矛盾。反之生成 $G$ 的族当然生成商。提升商的一组基即得 $d(G)$ 是最小生成元数。

**(b)** 对 $n$ 归纳构造表示。非平凡有限 $p$-群的中心含 $p$ 阶元素 $z$。将 $G/\langle z\rangle$ 的 $n-1$ 个生成元提升，并加上 $z$。把商表示中的每条关系改成「该关系字等于某个 $z$ 的幂」，再加 $z^p=1$ 及 $z$ 与每个其他生成元交换的 $n-1$ 条关系。新表示的群满射到 $G$，除去中央的 $z$ 后是阶 $p^{n-1}$ 的商，故阶至多 $p^n$，满射是同构。关系总数为 $(n-1)n/2+n$。第 15 题给出两个上界。若 $G=(\mathbb Z/p)^n$，可将 $n$ 个循环群的周期 $k[C_p]$-自由分解在 $k$ 上张量。它分解平凡模 $k$，且对 $k$ 应用 Hom 后微分全为零，因为 $1-\sigma$ 和范数都作用为零。次数一的秩为 $n$，次数二的秩为 $n+\binom n2$，给出两个等号。

**(c)** 令 $A=k[G]$、$\mathfrak m$ 为增广理想。它幂零：按 $|G|$ 归纳，取上述中心元 $z$ 后，$G/\langle z\rangle$ 的增广理想幂零，故 $\mathfrak m^L\subseteq(z-1)$ 对某个 $L$ 成立，而中心元 $(z-1)^p=0$。由 $A/\mathfrak m=k$，$A$ 是阿廷局部环。其极小自由分解的第 $i$ 项秩为 $\dim_k H^i(G,k)$，因为对 $k$ 应用 Hom 后微分全为零。记 $d=d(G),\,r=r(G)$、$a_l=\dim_k(\mathfrak m^l/\mathfrak m^{l+1})$、$P(t)=\sum a_l t^l$。

为得到所需的严格不等式，细化第 182 页第 15 题的估计。设 $K=\ker(P_1\to P_0)=\operatorname{im}(P_2\to P_1)\subseteq\mathfrak mP_1$，记其诱导过滤的次商维数为 $b_l$。因为 $d_1(\mathfrak m^lP_1)=\mathfrak m^{l+1}$，故 $b_l=d a_l-a_{l+1}$ 对 $l\ge1$ 成立：若一个类的微分落在 $\mathfrak m^{l+2}$，可用 $\mathfrak m^{l+1}P_1$ 中同像的元素修正到 $K$。又 $\mathfrak m^lP_2$ 映入 $\mathfrak m^{l+1}P_1$，所以
$$
\sum_{j=1}^l b_j\le r\sum_{j=0}^{l-1}a_j.
$$
设 $\mathfrak m^s\ne0,\ \mathfrak m^{s+1}=0$。因 $d>0$，有 $b_s=d a_s>0$，故 $r\ge1$。而 $\mathfrak m^sP_2$ 非零且映为零，所以 $d_2:P_2\to K$ 有非零的核，以上部分和不等式对充分大的 $l$ 严格。对 $0<t<1$ 乘权重 $t^l-t^{l+1}$ 求和，或在 $t=1$ 直接取总和，得到
$$
\sum_{l\ge1}b_l t^l<rtP(t)\qquad (0<t\le1).
$$
代入 $b_l$ 并乘 $t$，得 $(1-dt+rt^2)P(t)>0$。若 $d\ge2$ 取 $t=2/d$，得 $r>d^2/4$；若 $d=1$，上面的 $r\ge1$ 已足够。

**(d)** 用 $0\to\mathbb Z\xrightarrow{p}\mathbb Z\to k\to0$ 的长列。因 $H^1(G,\mathbb Z)=0$，有 $H^1(G,k)\simeq H^2(G,\mathbb Z)[p]$。同时有短正合列
$$
0\to H^2(G,\mathbb Z)/pH^2(G,\mathbb Z)\to H^2(G,k)
\to H^3(G,\mathbb Z)[p]\to0.
$$
第 6 题说明这些正次数的整系数群是有限的，且被 $|G|$ 杀掉。有限阿贝尔 $p$-群的模 $p$ 商与 $p$-挠子群同维，逐个循环直因子即可验证。因此短列给出 $r-d=\dim_k(H^3(G,\mathbb Z)\otimes_\mathbb Z k)$。

---

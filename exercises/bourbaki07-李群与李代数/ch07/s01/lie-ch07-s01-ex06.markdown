## 题面

**第 6 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

记号取自第一章 §3 习题 12。特别地，g 是李代数，M 是 g-模，而 $\mathrm{H}^{p}(\mathfrak{g},\mathrm{M})=\mathrm{Z}^{p}(\mathfrak{g},\mathrm{M})/\mathrm{B}^{p}(\mathfrak{g},\mathrm{M})$ 是 g 的以 M 为系数的 p 次上同调空间。

**a)** 证明 $\mathrm{B}^{p}(\mathfrak{g},\mathrm{M})$ 与 $\mathrm{Z}^{p}(\mathfrak{g},\mathrm{M})$ 在 g 的自然表示 $\theta$ （作用于上链空间 $\mathrm{C}^{p}(\mathfrak{g},\mathrm{M})$ ）之下稳定。由此得到 g 在 $\mathrm{H}^{p}(\mathfrak{g},\mathrm{M})$ 上的一个表示。证明此表示是平凡的（利用公式 $\theta = di + id$ ，见同前）。

**b)** 设 $\overline{k}$ 是 k 的代数闭包。设 $x \in g$ ，并用 $x_{M}$ 表示 M 上相应的自同态。设 $\lambda_{1}, \ldots, \lambda_{n}$ （相应地 $\mu_{1}, \ldots, \mu_{m}$ ）是 $\overline{k}$ 中 $ad_{g}x$ （相应地 $x_{M}$ ）的特征值，且按重数重复。证明自同态 $\theta(x)$ 在 $C^{p}(g, M)$ 上的特征值是诸 $\mu_{j} - (\lambda_{i_{1}} + \cdots + \lambda_{i_{p}})$ ，其中 $1 \leq j \leq m$ 且

$$
1 \leq i _ {1} <   i _ {2} <   \dots <   i _ {p} \leq n.
$$

试利用 a) 推出：$\mathrm{H}^{p}(\mathfrak{g},\mathrm{M})=0$ ，只要诸 $\mu_{j}-(\lambda_{i_{1}}+\cdots+\lambda_{i_{p}})$ 均不为零。

**c)** 假设表示 $\mathfrak{g} \to \operatorname{End}(\mathrm{M})$ 是忠实的，且 $x$ 满足条件：

$$
\mu_ {j _ {1}} + \dots + \mu_ {j _ {p}} \neq \mu_ {k _ {1}} + \dots + \mu_ {k _ {p + 1}}\tag{($S_{p}$)}
$$

对所有 $j_{1},\ldots,j_{p},k_{1},\ldots,k_{p+1}\in[1,m]$ 。

证明此时有 $\mathrm{H}^p (\mathfrak{g},\mathrm{M}) = 0$ （注意 $\lambda_{i}$ ，即 $\mathrm{ad}_{\mathfrak{g}}x$ 的特征值，形如 $\mu_j - \mu_k$ ，并应用 $b$ ）。

## 解答

**(a)** 上链微分 $d$ 与 $\theta(x)$ 交换（第一章 §3 第 12 题），故其核和像稳定，得到上同调上的作用。若 $df=0$，则 Cartan 恒等式给 $\theta(x)f=(d i_x+i_xd)f=d i_x f$，所以作用在上同调中为零。

**(b)** 延拓到 $\bar k$，把 $\operatorname{ad}x$ 与 $x_M$ 分别上三角化。通过 $C^p\simeq M\otimes\bigwedge^p\mathfrak g^*$，对偶作用在外幂的三角基上的对角项为 $-(\lambda_{i_1}+\cdots+\lambda_{i_p})$，再加上值空间的 $\mu_j$，就是所列各本征值。若这些值均非零，则 $\theta(x)$ 在上链空间可逆，故在其不变子商 $H^p$ 上也可逆。由（a）它又在该子商上为零，因此子商为零。

**(c)** 忠实性给出 $\mathfrak g\hookrightarrow\operatorname{End}(M)$，且伴随作用对应于 $[x_M,-]$。后者的本征值为 $\mu_j-\mu_k$，由 $M\otimes M^*$ 上三角化即见。因此若（b）中有零本征值，改写得到一个 $p$ 项的 $\mu$ 和等于一个 $p+1$ 项的 $\mu$ 和，违反 $S_p$，可应用（b）。

---

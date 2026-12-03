## 题面

设 K 为一个域，L 为 K 的子域，且 $(\mathrm{K}_{\alpha})_{\alpha\in I}$ 为 K 的子域的一个左有向族，使得 $L=\bigcap_{\alpha\in I}K_{\alpha}$ 。设 E 为 K 上的向量空间，且 $(a_{i})_{1\leqslant i\leqslant m}$ 为 E 的元素的一个有限族；证明若该族 $(a_{i})$ 在 L 上是自由的，则存在一个指标 $\alpha$ 使得 $(a_{i})$ 在 $K_{\alpha}$ 上是自由的。（对 m-r 作归纳论证，其中 r 是族 $(a_{i})$ 在 K 上的秩。）

## 解答

对每个子域 $K_\alpha$，令 $R_\alpha$ 是 $K_\alpha^m$ 中满足 $\sum_i\lambda_i a_i=0$ 的系数向量组成的左空间，记其维数为 $d_\alpha$。选 $\alpha_0$ 使整数 $d_{\alpha_0}$ 最小，记为 $d$。若 $K_\beta\subseteq K_{\alpha_0}$，则 $R_\beta$ 的 $K_{\alpha_0}$ 线性张成空间包含于 $R_{\alpha_0}$，且其维数仍为 $d_\beta$：一族在 $K_\beta^m$ 中线性无关，借行消元选主元，在扩大到 $K_{\alpha_0}$ 后仍独立。因此 $d_\beta\le d$，由极小性可知 $d_\beta=d$，且 $R_\beta$ 张成 $R_{\alpha_0}$。

若 $d>0$，在 $m$ 个坐标中选 $d$ 个，使坐标投影 $R_{\alpha_0}\to K_{\alpha_0}^d$ 同构（取基作行消元得到）。对每个 $K_\beta\subseteq K_{\alpha_0}$，同一投影限制为单射 $R_\beta\to K_\beta^d$，两边维数均为 $d$，所以也是同构。取 $K_{\alpha_0}^d$ 中第一个标准基元在 $R_{\alpha_0}$ 中的唯一原像 $w$。因相同方程在每个 $R_\beta$ 内也有解，由唯一性知 $w$ 的全部坐标属于这些 $K_\beta$。这部分子域的交仍是 $L$：左有向性保证对任意 $\alpha$，有同时包含于 $K_{\alpha_0}$ 与 $K_\alpha$ 的 $K_\beta$。故 $w\ne0$ 是 $L^m$ 中的非平凡关系，与假设矛盾。因此 $d=0$，在 $K_{\alpha_0}$ 上该族线性无关。

---

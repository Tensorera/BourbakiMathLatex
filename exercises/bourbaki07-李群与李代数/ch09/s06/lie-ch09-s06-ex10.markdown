## 题面

**第 10 题**

设 $\mathrm{H}$ 是 $\mathrm{G}$ 的一个闭子群；用 $dh$ 表示 $\mathrm{H}$ 上总质量为 1 的 Haar 测度。置 $\chi(\mathrm{G} / \mathrm{H}) = \sum_{i > 0} (-1)^i \dim_{\mathbf{R}} \mathrm{H}^i (\mathrm{G} / \mathrm{H})$。

**a)** 证明等式 $\chi(\mathrm{G}/\mathrm{H})=\overline{\int_{\mathrm{H}}}\det(1-\mathrm{Ad}_{\mathfrak{g}/\mathfrak{h}}h)\,dh$（利用《代数学》（Algèbre）第 X 章第~41 页，命题 11 以及附录 II，节 2，引理 1）。

**b)** 设 $\pi_{0}(\mathrm{H})$ 是 H 的连通分支的个数。证明

$\chi (\mathrm{G / H}) = 0$，若 $\mathrm{H_0}$ 不是极大秩

$\chi (\mathrm{G / H}) = w(\mathrm{G}) / w(\mathrm{H}_0)\pi_0(\mathrm{H})$，若 $\mathrm{H_0}$ 是极大秩。

## 解答

题面的 Euler 特征数之和应从 $i=0$ 开始（原书英文版也是如此）。若从 $i=1$ 开始，则因 $G/H$ 连通，题列右端以及 b) 的值均需减去 $1$；例如 $H=G$ 的商是一个点。

**a)** 由定理 2，计算上同调可用有限维复形 $G$-不变形式。在 $eH$ 取值，将其次数 $i$ 的部分等同于 $(\Lambda^i(\mathfrak g/\mathfrak h)^*)^H$。有限复形的 Euler 特征数等于各链群维数的交错和。Haar 平均投影的迹给出这些不变子空间的维数，将交错迹合成行列式便有
$$
\chi(G/H)=\int_H\det(1-\operatorname{Ad}_{\mathfrak g/\mathfrak h}h)\,dh .
$$
这里先得到对偶表示，利用 $h\mapsto h^{-1}$ 保持 Haar 测度可换回原表示。

**b)** 取 $H_0$ 的极大环面 $S$，扩张为 $G$ 的极大环面 $T$。用 a) 算 $\chi(G/S)$。若 $S\subsetneq T$，则 $\mathfrak t/\mathfrak s$ 给行列式中处处存在的不动方向，故 $\chi(G/S)=0$。若 $S=T$，该行列式是 Weyl 积分因子 $\prod_{\alpha>0}(1-\alpha(t))(1-\alpha(t)^{-1})$，故对概率 Haar 测度的积分为 $w(G)$。同理 $\chi(H_0/S)=w(H_0)$。纤维丛 $G/S\to G/H_0$ 的纤维为 $H_0/S$，由 Euler 特征数乘法性（在基的有限胞腔分解上做交错计数）得到
$$
\chi(G/S)=\chi(G/H_0)w(H_0).
$$
最后 $G/H_0\to G/H$ 是次数 $\lvert\pi_0(H)\rvert$ 的有限覆盖，Euler 特征数乘以覆盖次数。合并给出题列两种值，第二种明确为 $w(G)/(w(H_0)\lvert\pi_0(H)\rvert)$。

---

## 题面

**第 12 题**

设 H 是 G 的一个连通闭子群，h 是它的李代数。

**a)** 设 $\alpha$ 是 $\mathfrak{h}^*$ 的一个在 H 下不变的元素；证明存在元素 $\bar{\alpha}$（属于 $\mathfrak{g}^*$，在 H 下不变，且它到 $\mathfrak{h}$ 上的限制等于 $\alpha$）。证明元素 $d\bar{\alpha} \in \mathrm{Alt}^2(\mathfrak{g})$ 被 $i(\eta)$ 与 $\theta(\eta)$（对所有 $\eta \in \mathfrak{h}$）零化，且它在 $\mathrm{H}^2(\mathrm{G}/\mathrm{H})$ 中的类不依赖于 $\bar{\alpha}$ 的选取。这就定义了一个同态 $\varphi: \mathrm{H}^1(\mathrm{H}) \to \mathrm{H}^2(\mathrm{G}/\mathrm{H})$。

**b)** 以下假定 $\mathbf{G}$ 是半单的。证明 $\varphi$ 是一个同构。

**c)** 证明 $\mathrm{H}$ 是半单的当且仅当 $\mathrm{H}^2 (\mathrm{G / H}) = 0$。

$d$ ) 不假定 $\mathrm{H}$ 连通，定义一个同构 $(\mathfrak{h}^{*})^{\mathrm{H}}\to$ $\mathrm{H}^2 (\mathrm{G / H})$（把 $b$ ) 应用于 $\mathrm{H}_0$）。

## 解答

**a)** 令 $\mathfrak g=\mathfrak h\oplus\mathfrak h^\perp$，其中正交补由 $H$-不变内积给出。将 $\alpha$ 延拓为在补空间上为零的 $\bar\alpha$，即得到不变延拓。$d\bar\alpha$ 不变，因为 $d$ 与 $H$ 作用交换；而对 $\eta\in\mathfrak h$，
$$
i(\eta)d\bar\alpha=\theta(\eta)\bar\alpha-d(i(\eta)\bar\alpha)=0
$$
（末项为常数的微分）。因此它是水平且 $H$-不变的左不变二形式，下沉到 $G/H$。两个延拓之差本身已水平且 $H$-不变，故其外微分给商上的恰当二形式，两种延拓给同一类。由习题 5 a)，$(\mathfrak h^*)^H$ 与 $H^1(H)$ 等同，由此定义 $\varphi$。

**b)** $G$ 半单时 $H^1(G)=H^2(G)=0$（习题 5）。给定 $H^2(G/H)$ 的类，取 $G$-不变闭代表并拉回到 $G$。所得闭左不变二形式在左不变复形内是某个 $d\bar\alpha$，且 $\bar\alpha$ 唯一，因为闭左不变一形式为零。拉回的二形式在 $H$ 的右平移下不变；由唯一性，$\bar\alpha$ 也是 $H$-不变的一形式，故来自 a) 的构造，得满射。若 $\varphi(\alpha)=0$，由定理 2 可用商上的 $G$-不变一形式 $\beta$ 作原始形式。则 $d(\bar\alpha-q^*\beta)=0$，由同一唯一性得 $\bar\alpha=q^*\beta$，限制到 $\mathfrak h$ 为零。故 $\varphi$ 单射。

**c)** 在 b) 的半单 $G$ 假设下，$H^2(G/H)=0$ 当且仅当 $(\mathfrak h^*)^H=0$。对连通紧群，这一空间为中央李代数的对偶，因而它为零恰当 $H$ 半单。

**d)** 保持 $G$ 半单，取有限覆盖 $G/H_0\to G/H$，其换页群为 $H/H_0$。商空间的形式可认作覆盖上不变形式；有限群平均与 $d$ 交换，故其上同调为 $H^2(G/H_0)$ 中的不变部分。b) 的构造对于正规化 $H_0$ 的元素自然，故在 $\mathfrak h^*$ 一侧的换页作用是伴随作用，对它取不变量恰为 $(\mathfrak h^*)^H$。这给出所求同构。

---

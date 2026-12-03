## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 E 为复 Hilbert 空间。设 N 为从 $\mathcal{L}(\mathrm{E})$ 到 $\mathfrak{P}(\mathbf{C})$ 中的一个映射，使得

**a)** $N(u)$ 对每个 $u \in \mathcal{L}(\mathrm{E})$ 都是紧的；

**b)** $\mathrm{N}(\alpha u + \beta 1_{\mathrm{E}}) = \alpha \mathrm{N}(u) + \beta$ 对一切 $u \in \mathcal{L}(\mathrm{E})$ 与每个 $(\alpha, \beta) \in \mathbf{C}^{2}$ 成立；

**c)** $\mathrm{N}(u)\subset\{z\in\mathbf{C}\mid\mathcal{R}(z)\geqslant0\}$ 当且仅当 $u+u^{*}$ 是正的。

那么 $\mathrm{N}(u)=\overline{\iota(u)}$ 对一切 $u\in\mathcal{L}(\mathrm{E})$ 成立。（证明 $u\mapsto\overline{\iota(u)}$ 具有所指出的性质；设 $N_{1}$ 与 $N_{2}$ 为满足这些性质的映射；假设 $\mathrm{N}_{1}(u)$ 不包含于 $\mathrm{N}_{2}(u)$，求 C 中的 $\alpha$ 与 $\beta$，使 $\mathrm{N}_{2}(\alpha u+\beta)$ 包含于半平面 $\mathcal{R}(z)\geqslant0$ 而 $\mathrm{N}_{1}(\alpha u+\beta)$ 不然，再利用 c) 得出矛盾。）

## 解答

令 $K(u)=\overline{\iota(u)}$。它非空、紧、凸（Toeplitz–Hausdorff），仿射等变来自对单位向量取数值的公式。$K(u)$ 含于右闭半平面，等价于每个单位向量上 $u+u^*$ 的二次型非负，即等价于 $u+u^*$ 为正。

然而题给 a)–c) 只决定 $N(u)$ 的闭凸包。事实上对任意 $\alpha,\beta$，条件 b)、c) 决定 $N(u)$ 是否包含于 $\operatorname{Re}(\alpha z+\beta)\ge0$ 的半平面，且答案与 $K(u)$ 相同。取所有涵盖它的闭半平面的交，得到 $\operatorname{conv}N(u)=K(u)$。若再假设 $N(u)$ 凸，这即给出期望的唯一性。

原题未要求凸性，反例如下。令 $N(u)$ 为 $K(u)$ 在复平面中的边界。它是非空紧集，非零仿射映射保持边界，$\alpha=0$ 时两边都是单点，故 b) 成立。紧凸集等于其边界的凸包（若内部为空，边界就是它本身；否则内点在两边界点之间），所以它与边界被任一闭半平面包含的条件相同，故 c) 也成立。但对习题 5 的后移，$K(u)$ 是闭单位盘而 $N(u)$ 是单位圆，故结论一般不成立。

---

## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E、F、G 是巴拿赫空间，u 是 $\mathcal{L}^{c}(\mathrm{E};\mathrm{F})$ 的一个元素。

**a)** 设 v 是 $\mathcal{L}(\mathrm{E};\mathrm{G})$ 的一个元素。假设对每个 $\varepsilon > 0$ ，存在 C > 0，使得

$$
\| v (x) \| _ {\mathrm{G}} \leqslant \varepsilon \| x \| _ {\mathrm{E}} + \mathrm{C} \| u (x) \| _ {\mathrm{F}}
$$

对所有 $x\in \mathrm{E}$ 成立。则 $v\in \mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{G})$ 。

**b)** 设 w 是 $\mathcal{L}(\mathrm{F};\mathrm{G})$ 的一个单射元素。则对每个 $\varepsilon > 0$ ，存在 C > 0，使得

$$
\| u (x) \| _ {\mathrm{F}} \leqslant \varepsilon \| x \| _ {\mathrm{E}} + \mathrm{C} \| (w \circ u) (x) \| _ {\mathrm{G}}
$$

对所有 $x \in E$ 成立。

## 解答

**a)** 给定 $E$ 中有界序列 $(x_n)$，紧性允许取子列使 $u(x_n)$ 是 Cauchy 列。设 $\|x_n\|\le M$。对该子列的差应用给定估计，先取 $\varepsilon$ 使 $2M\varepsilon$ 任意小，再让下标足够大，使 $C\|u(x_n)-u(x_m)\|$ 也小。于是 $v(x_n)$ 的子列在 $G$ 中收敛，得到紧性。

**b)** 令 $K$ 为输入单位球之像在 $F$ 中的紧闭包。在紧子集 $K\cap\{\|y\|_F\ge\varepsilon\}$ 上，若非空，$\|wy\|_G$ 因 $w$ 单射具有正最小值 $\delta$。对输入单位球，若 $\|ux\|<\varepsilon$ 已有不等式；否则 $\|ux\|\le\|u\|\le(\|u\|/\delta)\|wux\|$。若紧子集为空只需第一种估计。由齐次性得一般结论。

---

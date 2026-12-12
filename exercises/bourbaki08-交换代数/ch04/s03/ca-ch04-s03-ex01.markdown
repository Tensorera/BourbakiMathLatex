## 题面

**第 1 题**

在第 1 节命题 1 的假设下，证明每个素理想 $\mathfrak{p} \in \operatorname{Ass}_f(\mathbf{M})$ （§ 2，习题 17）都是分次的，并且是包含 M 的某个齐次元素的零化子的素理想集的极小元。（先证明最大的分次理想 $\mathfrak{p}'$ （含于 A 的素理想 $\mathfrak{p}$ 中的）是素的，注意：若两个元素 $x, y$ 的乘积属于 $\mathfrak{p}'$ ，则它们最高次数的齐次分量（ $\neq 0$ ）的乘积也如此。再注意，若一个素理想包含某个元素 $z \in \mathbf{M}$ 的零化子，则它也包含诸齐次分量（ $\neq 0$ ）之属于 $z$ 者中至少一个的零化子。）

## 解答

用与加法相容的全序排列无挠分次群。先看任一素理想 $\mathfrak p$ 内的最大分次理想 $\mathfrak p^{\mathrm h}$。在 $A/\mathfrak p^{\mathrm h}$ 中，两个非零齐次元的积非零：若积在 $\mathfrak p^{\mathrm h}\subseteq\mathfrak p$，素性使一因子在 $\mathfrak p$，齐次性再使其在 $\mathfrak p^{\mathrm h}$。对非齐次元取两者最高非零项，乘积的最高项就是它们的乘积，仍非零。因此 $\mathfrak p^{\mathrm h}$ 素。

设 $z=\sum_{j=1}^r z_j$ 是其不同次数的非零分量。若 $a z=0$ 且 $a_d$ 是 $a$ 的最高分量，比较相应次数，$a_d z_j$ 是较高次数分量 $z_i$ 的倍数之和。因此自上而下归纳得 $a_d^r z_j=0$ 对所有 $j$ 成立。更一般地，若 $a^N z=0$，其最高可能分量为 $a_d^N$；若为零自然幂零，若非零，刚才的论证给它的某次幂零化每个 $z_j$。故 $a_d$ 在 $\sqrt{\operatorname{Ann}z}$ 中，且在各 $\sqrt{\operatorname{Ann}z_j}$ 中。把它从 $a$ 中减去仍在 $\sqrt{\operatorname{Ann}z}$ 中，再对有限个分量归纳。于是 $\sqrt{\operatorname{Ann}z}$ 为分次理想，并且
$$
\sqrt{\operatorname{Ann}z}=\bigcap_{j=1}^r\sqrt{\operatorname{Ann}z_j}.
$$
反向包含因为可取公共幂同时零化各分量。

若 $\mathfrak p$ 在 $\operatorname{Ann}z$ 上极小，则上述分次根理想包含于 $\mathfrak p^{\mathrm h}$，而 $\mathfrak p^{\mathrm h}$ 已证素，由极小性 $\mathfrak p=\mathfrak p^{\mathrm h}$。又 $\mathfrak p$ 包含这个有限交，因此包含其中某个 $\sqrt{\operatorname{Ann}z_j}$，且在其上仍极小（更小的素会包含整个交）。故具有所求齐次见证。

---

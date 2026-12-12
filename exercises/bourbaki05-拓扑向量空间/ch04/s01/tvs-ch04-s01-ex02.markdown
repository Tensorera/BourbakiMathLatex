## 题面

**a)** 设 F 与 G 是处于分离对偶中的两个向量空间。证明：若 F 对于 $\sigma(\mathrm{F}, \mathrm{G})$ 相对有界 (III, 第 43 页, 习题 6)，则 G 对于 $\sigma(\mathrm{G}, \mathrm{F})$ 相对有界。

**b)** 设 $\mathbf{F}$ 是一个向量空间，$\mathbf{G}_1, \mathbf{G}_2$ 是 $\mathbf{F}^*$ 的两个向量子空间，使得 $\mathbf{F}$ 与 $\mathbf{G}_1$ 以及与 $\mathbf{G}_2$ 都处于分离对偶中。证明：若 $\mathbf{F}$ 对于 $\sigma(\mathbf{F}, \mathbf{G}_1)$ 与 $\sigma(\mathbf{F}, \mathbf{G}_2)$ 都相对有界，则它对于 $\sigma(\mathbf{F}, \mathbf{G}_1 + \mathbf{G}_2)$ 也相对有界。

**c)** 假设 F 具有可数基。证明：对于 $\mathbf{F}^*$ 的每个与 F 处于分离对偶且具有可数基的向量子空间 G，F 对于 $\sigma(\mathrm{F},\mathrm{G})$ 相对有界（用归纳法定义 F 与 G 的两个基 $(a_n)$、$(b_n)$，使得 $\langle a_m, b_n \rangle = \delta_{mn}$）。

## 解答

这里相对有界指存在有界的桶，即闭、凸、均衡且吸收的有界集。

**(a)** 取 $F$ 中的弱有界桶 $D$。其极集 $D^\circ\subset G$ 弱闭且绝对凸。由 $D$ 弱有界，$D^\circ$ 吸收 $G$；由 $D$ 吸收 $F$，$D^\circ$ 在 $G$ 中弱有界。所以它是所需桶。

**(b)** 分别取弱有界桶 $D_1,D_2$，则 $D_1\cap D_2$ 对较强的 $\sigma(F,G_1+G_2)$ 闭，且绝对凸、吸收。对 $g_1+g_2$ 的配对由两项分别在各自桶上的界控制，故交集弱有界。

**(c)** 有限维情形显然。无限维时交替处理 $F,G$ 的两列生成向量。已构造有限双正交对 $a_i,b_i$ 后，若下一个需加入的 $a$ 不在已得张成中，令 $a'=a-\sum_i\langle a,b_i\rangle a_i$。它非零并消去所有 $b_i$。由分离性取 $b$ 使 $\langle a',b\rangle\ne0$，从 $b$ 中减去 $\sum_i\langle a_i,b\rangle b_i$ 后再归一化，即得新双正交对。轮到 $G$ 时交换角色。所得两列为各自的基。令 $D=\{x:\sum_i|\langle x,b_i\rangle|^2\le1\}$，它是有限部分和定义的闭集之交，所以弱闭，且绝对凸吸收。每个 $g$ 是有限多个 $b_i$ 的线性组合，故在 $D$ 上有界。

---

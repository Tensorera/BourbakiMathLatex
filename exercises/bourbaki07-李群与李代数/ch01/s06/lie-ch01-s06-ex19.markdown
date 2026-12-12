## 题面

**第 19 题**

第 6 节的约定除非另有说明均有效。

设 $g$ 为约化李代数，$U$ 为其包络代数，$Z$ 为 $U$ 的中心，$V$ 为 $U$ 中由形如 $uv - vu$（ $u \in U, v \in U$ ）的元素生成的子空间。

**(a)** U 是 Z 与 V 的直和。（把第 3 节命题 6 应用于表示 $x \mapsto \mathrm{ad}_U x$（$\mathfrak{g}$ 在 U 上的表示），并注意在第 2 节第 7 号定理 1 的推论 4 的分解 $\mathrm{U} = \sum_{n} \mathrm{U}^n$ 中，诸 $\mathrm{U}^n$ 在该表示下稳定。）

**(b)** 设 $u \mapsto u^{\natural}$ 为 U 到 Z 上平行于 V 的投影。证明 $(uv)^{\natural} = (vu)^{\natural}, (zu)^{\natural} = zu^{\natural}$ 对一切 $u \in \mathrm{U}, v \in \mathrm{U}, z \in \mathrm{Z}$ 成立。

**(c)** 设 R 为 U 的双边理想。证明 $\mathbf{R} = (\mathbf{R} \cap \mathbf{Z}) + (\mathbf{R} \cap \mathbf{V})$。（为证 R 的元素 r 在 V 中的分量属于 R，归结为 K 代数闭的情形；注意 R 在 U 上的表示 $\rho$（它延拓 $x \mapsto ad_{U}x$）下稳定；把 r 分解为它在诸 $U^{n}$ 中的分量；最后，把《代数》第 VIII 章第 4 节第 2 号定理 1 的推论 2 应用于 $\rho$ 在 $U^{n}$ 上的限制。）

**(d)** 设 $\mathbf{R}'$ 为 $Z$ 的理想。设 $\mathbf{R}_1$ 为 $U$ 中由 $\mathbf{R}'$ 生成的双边理想。证明 $\mathbf{R}_1 \cap Z = \mathbf{R}'$。（利用 (b)。）

## 解答

**(a)** 由 PBW 对称化，$U$ 在伴随作用下是各 $\mathfrak g$-稳定有限维子空间 $U^n\simeq S^n\mathfrak g$ 的直和。因为中心的伴随作用为零，且半单因子由 Weyl 定理完全可约，每个 $U^n$ 都完全可约。任一完全可约模按其平凡与非平凡简单分量分解为不变元与 $\mathfrak g$ 作用所张的子空间的直和。因此对 $U$，两部分分别为 $Z$ 和 $[\mathfrak g,U]$。又恒等式 $[ab,c]=[a,bc]+[b,ca]$ 允许把任意 $U$ 中的交换子用 $\mathfrak g$ 中首因子递归展开，所以 $[\mathfrak g,U]$ 的线性张成就是 $V$。

**(b)** 因 $uv-vu\in V$，第一式成立。$ZV\subseteq V$，因为 $z[u,v]=[zu,v]$。乘 $z$ 保持两个分量，故投影满足第二式。

**(c)** 给 $r\in R$，将它放入有限个 $U^n$ 的和 $E$；该和完全可约。在其中 $R\cap E$ 是伴随子模，因为 $R$ 是双边理想。其不变量与作用空间的直和分解，分别包含在 $Z$ 和 $V$，按全空间分解的唯一性，两者正是 $r$ 的两个分量。故均属于 $R$。

**(d)** $\mathbf R_1$ 的每个元素可写成 $\sum_i z_i u_i$，其中 $z_i\in\mathbf R'$，因为这些生成元中心化 $U$。若此和属于 $Z$，由（b）它等于自身投影 $\sum_i z_i u_i^\natural\in\mathbf R'$。反向包含由定义立即成立。

---

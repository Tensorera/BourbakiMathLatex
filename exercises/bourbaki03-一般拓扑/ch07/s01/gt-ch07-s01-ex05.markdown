## 题面

设 G、$G'$ 是 $R^{n}$ 的两个闭子群，满足 $G' \subset G$ ，又设 V（相应地 $V'$ ）是包含在 G（相应地 $G'$ ）中的最大向量子空间。证明存在一个与 V 互补的向量子空间 W，使得 G 是 V 与离散群 $K = W \cap G$ 的直和，并且 $G'$ 是 $V \cap G'$ 与 $K \cap G' = W \cap G'$ 的直和。（若 U 是与 $V'$ 互补的向量子空间，用习题 3 证明离散群 $U \cap G'$ 是 $U \cap V \cap G'$ 与一个离散群 $K'$ 的直和，并取 W 为包含 $K'$ 的一个向量子空间。）由此推出：

a) 商群 $G/G'$ 同构于形如

$$
\mathbf {R} ^ {p} \times \mathbf {T} ^ {q} \times \mathbf {Z} ^ {r} \times \mathbf {F},
$$

的乘积群，其中 F 是有限交换群。

b) 形如 $R^{p} \times T^{q} \times Z^{r} \times F$ （F 有限且交换）的群的每个闭子群和每个豪斯多夫商群都具有同样的形式。

## 解答

选 $V'$ 的向量补空间 $U$，写 $G'=V'\oplus D$，其中 $D=G'\cap U$ 离散。由第 3 题，$D\cap V$ 在 $D$ 中有直和补 $D_1$。设 $\pi:\mathbf R^n\to\mathbf R^n/V$。闭群结构定理给出 $\pi(G)$ 离散，且 $\pi|_{D_1}$ 为单射。故 $D_1$ 的整基投影后是离散群 $\pi(D_1)$ 的整基，因而实线性无关。这表明 $\operatorname{span}D_1$ 与 $V$ 交为零。选含 $\operatorname{span}D_1$ 的 $V$ 的向量补空间 $W$。令 $K=G\cap W$，闭群结构定理给 $G=V\oplus K$，而上述构造给 $G'=(G'\cap V)\oplus D_1$ 且 $D_1=G'\cap W=K\cap G'$。这些直和也是拓扑直和，因为相应环境向量投影连续。

**(a)** 于是 $G/G'\simeq V/(G'\cap V)\times K/D_1$，为拓扑群同构。前一因子是实向量空间除以其闭子群；先去掉 $V'$，剩余离散格可选实坐标变为某些轴上的 $\mathbf Z$，故该因子形如 $\mathbf R^p\times\mathbf T^q$。$K/D_1$ 是有限生成阿贝尔离散群，形如 $\mathbf Z^r\times F$。

**(b)** 将 $F$ 写成若干有限循环群的积，就可把所给乘积实现成某个欧氏闭子群 $G$ 除以其闭子群 $G'$：每个圆用 $\mathbf R/\mathbf Z$，每个循环群用 $\mathbf Z/m\mathbf Z$，其余因子用自身除以零。商中任意闭子群来自包含 $G'$ 的闭原像 $H$，该子群拓扑同构于 $H/G'$（商开映射限制到饱和子集仍开）。相应的 Hausdorff 商是 $G/H$。对这两个比值分别应用 (a)。

---

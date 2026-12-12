## 题面

设 G 是 $R^{n}$ 的一个子群，不必是闭的，秩为 p，又设 V 是包含在 $\overline{G}$ 中的最大向量子空间。若 V 的维数 $q \leqslant p$ ，证明 G 是 $V \cap G$ 与一个秩为 p - q 的离散子群的直和，该离散子群包含在与 V 互补的一个向量子空间中[注意，对每个 $x \in \overline{G}$ ，$(x + V) \cap G$ 在线性簇 $x + V$ 中稠密]。

## 解答

取 $V$ 的向量补空间，令 $\pi$ 为沿 $V$ 到该补空间的投影。由闭群结构定理，$D=\pi(\overline G)$ 是离散格。由 $G$ 在 $\overline G$ 稠密且 $D$ 离散，$\pi(G)=D$，并且 $G$ 在 $\overline G$ 的每条 $V$ 陪集中均稠密。又因 $\operatorname{span}G=\operatorname{span}\overline G$，而 $\overline G=V\oplus D$，$D$ 的秩为 $p-q$。

取 $D$ 的整基各元素在 $G$ 的一个提升，令 $D_1$ 为它们生成的群。投影基实线性无关，故提升的实跨度与 $V$ 交为零，且 $D_1$ 离散。将其跨度延伸成 $V$ 的向量补空间。由于 $\pi$ 把 $D_1$ 同构到 $D$，任何 $G$ 元素都唯一写成 $G\cap V$ 的点与 $D_1$ 点之和。

---

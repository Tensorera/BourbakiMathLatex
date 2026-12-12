## 题面

**第 15 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 k 代数闭。设 g 是李代数，h 是 g 的嘉当子代数，A 是 g 的子集。假设 A 在 g 中稠密（按 Zariski 拓扑）且在 $\operatorname{Aut}_{e}(\mathfrak{g})$ 下稳定。证明 $A \cap h$ 在 h 中稠密。（设 X 是 $A \cap h$ 的闭包，$U = h - X$ 。假设 $U \neq \varnothing$ 。用引理 2 的记号，$U \times \mathfrak{g}^{\lambda_{1}}(\mathfrak{h}) \times \cdots \times \mathfrak{g}^{\lambda_{p}}(\mathfrak{h})$ 在 F 下的像包含 g 的一个非空开子集。由于该像含于 g-A，这与 A 在 g 中稠密矛盾。）

## 解答

若 $A\cap\mathfrak h$ 的闭包 $X\ne\mathfrak h$，则 $U=\mathfrak h\setminus X$ 是非空开集。取本节引理 2 中的多项式映射
$$
F(h,x_1,\ldots,x_p)=\exp(\operatorname{ad}x_1)\cdots\exp(\operatorname{ad}x_p)h,
$$
其中 $x_i\in\mathfrak g^{\lambda_i}(\mathfrak h)$ 且各 $\lambda_i\ne0$。在 $U$ 内可选正则 $h_0$，因为 $\mathfrak h$ 的正则元开且稠密。此时在 $(h_0,0,\ldots,0)$ 的微分在 $\mathfrak h$ 上为恒等，在各权空间上为 $-\operatorname{ad}h_0$，皆可逆。因此限制到 $U$ 的积仍为支配多项式映射，且其像包含非空 Zariski 开集（附录 I 命题 3）。然而每个像由 $U$ 中元素施初等自同构得到。由 $A$ 在这些自同构下稳定，所有像仍不在 $A$，与稠密性矛盾。

---

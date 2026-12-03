## 题面

设 p 是一个素数。用 C 表示形如 $(\mathbf{Z}/p^{2}\mathbf{Z})^{n} \oplus (\mathbf{Z}/p^{3}\mathbf{Z})^{m}$（$n, m \in N$）的 Z-模的类所成之集。

a) 证明 $\mathcal{C}$ 是加性的但不是遗传的。最小的遗传集 $\mathcal{H}$（它包含 $\mathcal{C}$）是什么？

b) 证明 C 型模的每个短正合列都分裂。描述群 $\mathrm{K}(\mathcal{C})$。

c) 构造一个正合列

$$
0 \to \mathrm{M} _ {0} \to \mathrm{M} _ {1} \to \mathrm{M} _ {2} \to \mathrm{M} _ {3} \to \mathrm{M} _ {4} \to 0
$$

（由 C 型模组成），使得 $M_{0} \oplus M_{2} \oplus M_{4}$ 与 $M_{1} \oplus M_{3}$ 在 $\mathrm{K}(\mathcal{C})$ 中的类不相同。

d) 从 $\mathrm{K}(\mathcal{C})$ 到 $\mathrm{K}(\mathcal{H})$ 的自然同态是否是单射？

## 解答

写 $P_i=\mathbb Z/p^i\mathbb Z$。

**(a)** 零模以及两个指定类型模的直和仍属于 $\mathcal C$，故 $\mathcal C$ 加性。但 $P_2$ 有子模 $P_1$，后者不属于 $\mathcal C$。由有限阿贝尔群的分解定理，所有有限且被 $p^3$ 消灭的群恰是 $P_1,P_2,P_3$ 的有限直和。它们构成遗传集，且任何包含 $\mathcal C$ 的遗传集均需包含这三个生成类型。所以这就是 $\mathcal H$。

**(b)** 对形如 $0\to U\to E\to V\to0$ 的短正合列，三个模都可视为 $R=\mathbb Z/p^3\mathbb Z$ 上的模。$V$ 中的各 $P_3=R$ 直和项可由投射性从正合列分离。$U$ 中的 $P_3$ 直和项也可分离：其一个生成元在 $E$ 中阶为 $p^3$，故在 $E$ 的某个 $P_3$ 坐标中为单位，投影到这个坐标再乘以逆元，给出对该项的收缩。逐个分离后，可设 $U=P_2^a$、$V=P_2^b$，且 $E$ 仍为 $\mathcal C$ 型。

取 $U$ 的基 $u_i$ 和 $V$ 的基的提升 $e_j$。完整关系可以取 $p^2u_i=0$、$p^2 e_j=\sum_i p\,b_{ij}u_i$，这是因为 $p^3 E=0$，且除去这些关系后，任何和为零的线性组合必先在 $V$ 中为零，再在 $U$ 中为零。这里 $(b_{ij})$ 的系数视为模 $p$。分别改变两个基（可将可逆模 $p$ 矩阵提升到模 $p^2$），可把这个矩阵化为只在前 $t$ 个对角位置等于 $1$ 的矩阵。每个非零对角项给出关系 $p^2 e=p u,\ p^2u=0$，用 $v=u-pe$ 改变生成元后成为 $p^3e=0,\ pv=0$，因而该块是 $P_3\oplus P_1$。若 $t>0$，就与 $E\in\mathcal C$ 矛盾。因此 $t=0$，每个 $e_j$ 都可取被 $p^2$ 消灭，故正合列分裂。

所以 $\mathrm K(\mathcal C)$ 是以 $[P_2],[P_3]$ 为基的自由阿贝尔群。确实，分裂关系只给出直和可加性，而两个循环类型的重数是独立的可加不变量。

**(c)** 可取
$$
0\longrightarrow P_2\xrightarrow{\ p\ }P_3
 \xrightarrow{\ p\ }P_2\xrightarrow{\ p^2\ }P_3
 \xrightarrow{\ \mathrm{mod}\ p^2\ }P_2\longrightarrow0.
$$
图中的乘法均在相应目标模取类。各非零的中间像依次为 $pP_3,pP_2,p^2P_3$，直接检查均等于下一映射的核。偶、奇两侧的类分别为 $3[P_2]$、$2[P_3]$，在自由群中不同。

**(d)** $\mathcal H$ 中的模的组成因子都是 $P_1$，所以 $\mathrm K(\mathcal H)\simeq\mathbb Z$，同构由组成长度给出。自然映射将 $[P_2],[P_3]$ 分别送到 $2,3$，故其核为 $\mathbb Z(3[P_2]-2[P_3])$，并非单射。

---

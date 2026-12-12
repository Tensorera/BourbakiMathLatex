## 题面

给定 $n$ 个点 $x_{i} (1 \leqslant i \leqslant n)$（在一个 Hausdorff 准希尔伯特空间 $E$ 中），我们把这 $n$ 个点的 Gram 行列式理解为行列式

$$
\mathrm{G} (x _ {1}, \dots , x _ {n}) = \det (\langle x _ {i} | x _ {j} \rangle).
$$

**a)** 证明 $\mathrm{G}(x_{1},\ldots,x_{n})\geqslant0$，且为使 $x_{1},\ldots,x_{n}$ 构成一个无关组，必须且只需 $\mathrm{G}(x_{1},\ldots,x_{n})\neq0$（假设 $\dim(\mathrm{E})\geqslant n$，考虑一个包含 $x_{1},\ldots,x_{n}$ 的 n 维子空间的正交基）。

**b)** 证明：若 $x_{1},\ldots,x_{n}$ 是 E 中的一个无关组，则一点 $x\in E$ 到由 $x_{1},\ldots,x_{n}$ 生成的向量子空间 V 的距离等于 $(\mathrm{G}(x,x_{1},\ldots,x_{n})/\mathrm{G}(x_{1},\ldots,x_{n}))^{1/2}$（求出 x 在 V 上的正交投影的表达式）。

**c)** 设 $(x_{n})$ 是 E 中的点的无穷序列。为使族 $(x_{n})$ 拓扑无关，必须且只需：对每个整数 p>0，

$$
\sup _ {n} \left(\mathrm{G} \left(x _ {1}, \dots , x _ {p - 1}, x _ {p + 1}, \dots , x _ {n}\right) / \mathrm{G} \left(x _ {1}, \dots , x _ {n}\right)\right) <   + \infty
$$

（利用 b)）。

## 解答

**a)** Gram 矩阵为半正定，因为其二次型是系数线性组合的范数平方。可逆性恰是系数映射单射；对角化遂得行列式非负及所需条件。

**b)** 令 $p$ 为到有限维张成 $V$ 的正交投影；其系数由可逆 Gram 线性系统 $\langle x-\sum a_i x_i,x_j\rangle=0$ 给出。Gram 行列式在把首向量换成 $x-px$ 时不变（对相应的行与列同时作消元）。新首向量正交于其余各项，故整个行列式等于 $\|x-px\|^2G(x_1,\ldots,x_n)$。

**c)** 默认每个有限子族线性无关，若出现零分母而原族相关就不能拓扑无关。对 $n\ge p$，b) 说明所给商是 $x_p$ 到其余前 $n$ 项张成的距离平方的倒数（空 Gram 行列式取 $1$）。这些距离递减至 $x_p$ 到所有其余向量闭张成的距离。拓扑无关恰要求每个该距离严格正，故等价。

---

## 题面

若把集 X 上的每个滤子对应到集 $X' = X \cup \{\omega\}$ 上相应的拓扑（第 5 目），则有以下诸命题：

a) 若拓扑 $\mathfrak{C}$（$\mathbf{X}'$ 上的）比一个滤子 $\mathfrak{F}$（$\mathbf{X}$ 上的）所相应的拓扑细，则 $\mathfrak{C}$ 或者是离散拓扑，或者是一个比 $\mathfrak{F}$ 细的滤子所相应的拓扑。逆命题如何？

b) 与 X 上的一个滤子集 $\Phi$ 中诸滤子相应的拓扑的下确界，是与属于 $\Phi$ 的诸滤子之交相应的拓扑。

c) 设 $\mathfrak{G}$ 是 X 的子集所成的一个集，$\mathfrak{G}'$ 是形如 $\mathbf{M} \cup \{\omega\}$（其中 $\mathbf{M} \in \mathfrak{G}$）的 X' 的子集所成的集。用 $\mathfrak{G}$ 记 $\mathfrak{G} \cup \mathfrak{P}(\mathbf{X})$。若 $\mathfrak{G}$ 生成一个滤子 $\mathfrak{F}$，试证 $\mathfrak{G}$ 是 X' 上与 $\mathfrak{F}$ 相应的拓扑的一个子基。若 $\mathfrak{G}$ 不是滤子子基，$\mathfrak{G}$ 生成的是什么拓扑？

d) $\mathfrak{F}$ 是 $\mathbf{X}$ 上的超滤子，当且仅当 $\mathbf{X}'$ 上相应的拓扑是 $\mathbf{X}$-极大的（$\S 3$，习题 11）。

## 解答

记 $\tau(\mathfrak F)$ 为 $X$ 中任意子集皆开，而含 $\omega$ 的开集恰为 $\{\omega\}\cup M$、$M\in\mathfrak F$ 的拓扑。

**(a)** 在细化中 $X$ 的各子集仍开。若 $\{\omega\}$ 开则离散；否则含 $\omega$ 的开集在 $X$ 上的迹形成真滤子，包含 $\mathfrak F$，原拓扑就是其相伴拓扑。逆向由定义成立。

**(b)** 一个含 $\omega$ 的集合在所有拓扑中开，当且仅当其迹属于所有滤子。对于非空滤子族这就是交滤子的相伴拓扑。若族为空，下确界是离散拓扑，此时集合族的空交为整个幂集。

**(c)** 有限相交的含 $\omega$ 子基元在 $X$ 中的迹，恰是 $\mathfrak G$ 的有限交；添上 $X$ 的任意子集为开集，就可使每个包含该迹的集合连同 $\omega$ 成为开集。由此得到所生成滤子的拓扑。若 $\mathfrak G$ 不是滤子子基，则其有限交可为空，该有限交对应的开集为 $\{\omega\}$，故生成离散拓扑。

**(d)** 上述拓扑的细化仍在 $X$ 上诱导离散拓扑；其中恰有非离散的细化保持 $X$ 稠密，因为 $\omega$ 不能成为开单点。依 (a)，这些细化恰对应包含 $\mathfrak F$ 的真滤子。所要求的极大性因此正是超滤子的极大性。

---

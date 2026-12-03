## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为幺 Banach 代数，$x \in A$，U 为 $\mathrm{Sp}_{\mathrm{A}}(x)$ 的一个只有有限多个连通分支 $U_{i}$（$i \in I$）的开邻域，且 $f \in \mathcal{O}(\mathrm{U})$。为使 $f(x) = 0$，充要条件是下列条件被满足：

**(i)** 对每个使 $\mathrm{Sp}_{\mathrm{A}}(x)\cap\mathrm{U}_{i}$ 为无限集或含有一个不是预解式极点的点的 i，有 $f|U_{i}=0$；

**(ii)** 预解式的每个 $p$ 阶极点都是 $\geqslant p$ 的阶 $f$ 的零点。（关于 (ii) 的必要性，按习题 8 的方式论证。）

## 解答

设 $K=\operatorname{Sp}_A(x)$。每个 $K_i=K\cap U_i$ 是 $K$ 的开闭子集，故紧。若 $f(x)=0$，由谱映射知 $f$ 在 $K$ 上为零。若某 $K_i$ 无限，它在自身内有聚点，故恒等定理给出 $f|_{U_i}=0$。

若 $f|_{U_i}$ 非零，则 $K_i$ 为有限集，其中每个点是 $K$ 的孤立点。对其中一点 $\lambda$，用 Riesz 投影 $e_\lambda$ 将演算限制到角代数 $e_\lambda A e_\lambda$，其中 $x_\lambda=xe_\lambda$ 的谱为 $\{\lambda\}$。设 $f(z)=(z-\lambda)^m g(z)$、$g(\lambda)\ne0$。由 $g(x_\lambda)$ 可逆及 $f(x_\lambda)=0$，得 $(x_\lambda-\lambda e_\lambda)^m=0$。角代数中的预解式遂为有限的负幂级数，故原预解式在 $\lambda$ 的极点阶数至多 $m$（其余谱部分的预解式在此全纯）。这样就证明 (i)、(ii)，包括 $f$ 恒零于所在分支时零阶可视为无穷。

反过来，按各个 $K_i$ 的 Riesz 投影分解演算。在 (i) 所述的分量，函数为零，演算即为零。其余非空分量只含有限个孤立谱点，进一步按单点投影分解。若某点是 $p$ 阶极点，比较 Laurent 系数或用谱投影公式，得 $(x_\lambda-\lambda e_\lambda)^p=0$；(ii) 给出 $f$ 在该点至少有 $p$ 阶零，故 $f(x_\lambda)=0$。把所有分量相加，得 $f(x)=0$。

---

## 题面

在以下习题中，所考虑的代数均以 C 为基域。

设 A 为无根的正则交换 Banach 代数。假设 A 的每个闭理想都是一些正则极大理想的交。设 $x \in A$。设 F 为 $\mathcal{G}'(x)$ 的零点集。则 x 是形如 $u_{n}x$ 的元素的极限，其中 $u_{n} \in A$ 且 $\mathcal{G}(u_{n})$ 在 F 的一个邻域中为零。（设 J 为使 $y \in A$ 具有与 F 不相交的紧支撑的 $\mathcal{G}(y)$ 所成的集合。我们有 $x \in \overline{J}$。利用 I，第 91 页的命题 4。）特别地，A 满足 Ditkin 条件。

## 解答

令 $F=\{\chi:\mathcal Gx(\chi)=0\}$，并取题给的理想 $J$。由 I 第 91–92 页命题 4，$V(J)=F$，因特征连续也有 $V(\overline J)=F$。按闭理想都为正则极大理想之交的假设，$\overline J=\Upsilon(F)$，故 $x\in\overline J$。取 $y_n\in J$ 趋于 $x$。

又 $V(Ax)=F$。命题 4（或其推论 2）给出 $y_n\in Ax$，故写 $y_n=v_nx$。由正则性，取 $w_n$ 的 Gelfand 变换在 $\operatorname{supp}\mathcal Gy_n$ 上等于 $1$、且有与 $F$ 不交的紧支撑。令 $u_n=w_nv_n$，则 $\mathcal Gu_n$ 在 $F$ 的某邻域为零，且 $u_nx=w_ny_n=y_n$，最后等式由无根性得出。因而 $u_nx\to x$。对于 $\chi\in X(A)$ 且 $\chi(x)=0$，这直接给出 Ditkin 条件。非幺时，$\mathcal Gu_n$ 的紧支撑还使其在零特征的邻域为零，故也给出该点的条件。

---

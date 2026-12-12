## 题面

**第 16 题**

设 A 为交换 Noether 环，m 为 A 的理想，E 为带 m-进拓扑的有限生成 A-模。对于每个无限集 I，令 $E_{I}$ 表示 E 中元素族 $(x_{i})_{i\in I}$ 的集合，其中 lim $x_{i}=0$ 是相对于 I 的有限子集补集滤子而言的；它是乘积 A-模 $E^{I}$ 的子模。

**(a)** 证明若 $0 \rightarrow E' \rightarrow E \rightarrow E'' \rightarrow 0$ 是有限生成 A-模的正合列，则相应的序列 $0 \rightarrow E_{1}' \rightarrow E_{1} \rightarrow E_{1}'' \rightarrow 0$ 也是正合的。

**(b)** 对每个 A-模 E 定义一个典范 A-同态 $A_{I} \otimes_{A} E \to E_{1}$，并证明它是同构（先在 E 自由且有限生成时验证，再使用 (a)）。

**(c)** 由 (b) 推出 $A_{I}$ 是忠实平坦 A-模。

## 解答

记 $E_I$ 为题定趋零族的模（题面中的下标 $1$ 指 $I$）。

**(a)** 对有限生成 Noether 模的正合列，Artin–Rees 使首项的进拓扑等于诱导拓扑，故取趋零族后在前两处正合。若 $I$ 可数，给趋零族选逐坐标提升，并要求提升落在尽可能深的 $\mathfrak m^n E$，深度可截在该坐标的枚举下标（由满射 $\mathfrak m^n E\to\mathfrak m^n E''$），从而提升也趋零。若 $E''$ 的进拓扑分离，任意趋零族至多有可数个非零坐标：它们都落在各次邻域的有限例外集的并。此时对任何 $I$ 都可按可数情形提升，因而当 $\mathfrak m\subseteq\operatorname{Jac}(A)$ 时结论成立。

一般不满射。令 $A=\mathbb Z$、$\mathfrak m=(2)$，取 $0\to3\mathbb Z\to\mathbb Z\to\mathbb Z/3\to0$ 及不可数 $I$。常值 $\bar 1$ 族在进拓扑最粗的 $\mathbb Z/3$ 中趋零；但 $\mathbb Z$ 的任何 $2$-进趋零族只有可数个非零坐标，不可能提升它。

**(b)** 典范映射由 $(a_i)\otimes x\mapsto(a_ix)$ 给出。在有限自由模上它显然逐坐标同构；若 $E$ 有限生成且 (a) 适用，取有限自由表示，应用 (a) 和张量积的右正合性对比余核，即得同构。原文对任意 $E$ 的断言过强：即使 $A=\mathbb Z_p$、$I=\mathbb N$，取无限自由 $E=\bigoplus_i A e_i$，则 $(p^i e_i)_i$ 趋零，但任何张量元素的全部坐标均落入由有限个固定 $E$ 元素生成的子模，其基支撑受一个有限集限制，故该族不在像内。

**(c)** 若 $\mathfrak m\subseteq\operatorname{Jac}(A)$ 或 $I$ 可数，由 (b) 对有限生成理想 $J$ 应用，$J\otimes_A A_I\to A_I$ 识别为趋零族的包含，故由理想判据平坦。任一个坐标单独构成 $A_I$ 的 $A$-直因子，所以忠实平坦。

一般甚至平坦性不成立。取 $A=k[x,y]/(xy)$，$\mathfrak m=(1-x)$，$I$ 不可数。将 $A$ 识别为常数项相同的 $k[x]$ 与 $k[y]$ 的对，则 $\bigcap_n(1-x)^nA=(y)$（第一坐标须可被任意次 $1-x$ 整除，故为零）。常值族 $z=(y)_I$ 属于 $A_I$ 且 $xz=0$，而 $\operatorname{Ann}_A(x)=(y)$。若平坦，由单方程判别法须有 $z=y(t_i)$，其中 $(t_i)\in A_I$。任何这样的趋零族在除了可数个以外的坐标均落在 $(y)$，在那里 $yt_i\in(y^2)$，不能等于 $y$。故不平坦。

---

## 题面

**第 19 题**

设 A 为局部 Krull 整环，m 为其极大理想；若 $\mathbf{A}' = (\mathbf{A}[\mathbf{X}])_{\mathfrak{m}\mathbf{A}[\mathbf{X}]}$ ，证明 $\mathbf{C}(\mathbf{A})$ 与 $\mathbf{C}(\mathbf{A}')$ 典范同构。（使用习题 12 (c)，应用第 10 节命题 17 的判别准则。）

## 解答

令 $R=A[X]$。由 Krull 多项式环类群定理，$C(A)\simeq C(R)$。证明局部化 $R\to A'$ 不改变类群，只需证明每个与 $R\setminus\mathfrak mR$ 相交的高度一素理想 $P$ 都主。垂直素理想 $\mathfrak pR$ 全含于 $\mathfrak mR$，故所考察的是某个 $K[X]$ 中不可约元 $g$ 的素理想向 $R$ 的收缩。

取 $f\in P\setminus\mathfrak mR$。因 $A$ 局部，$f$ 的系数生成单位理想。在 $K[X]$ 中写 $f=gh$，分别清分母得 $g_0,h_0\in A[X]$，且 $g_0h_0=cf$，$c\in A\setminus0$。其乘积的系数理想为主理想 $Ac$，所以由习题 12 (c)，$g_0,h_0$ 的系数理想均为主。除去 $g_0$ 的系数理想生成元，得本原的 $g_1\in A[X]$，仍与 $g$ 在 $K[X]$ 中相伴。若 $u\in P$，有 $u=g_1 v$，$v\in K[X]$。对 $A$ 的每个本性赋值用 Gauss 公式，$g_1$ 的最小系数赋值为零，故 $v$ 的最小系数赋值非负。由 Krull 交表示，$v\in A[X]$。所以 $P=A[X]g_1$ 主。类群局部化定理给出 $C(R)\simeq C(A')$，合并即得。

---

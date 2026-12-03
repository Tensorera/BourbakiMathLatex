## 题面

设 A = K 或 A = K(i)。设 R 是 A 上一个 n 阶埃尔米特矩阵；称 R 具有符号差 $(s, t)$，如果 $A^{n}$ 上以 R 为其关于典范基的矩阵的埃尔米特型具有符号差 $(s, t)$。以 $\Delta_{k}$ 记从 R 中删去指标 > k 的行与列所得的 R 的主子式；假设 $\Delta_{s+t} \neq 0$，且对任何指标 $k < s + t$，$\Delta_{k}$ 与 $\Delta_{k+1}$ 不同时为零（参见 § 6 习题 1 b)）。证明：若 $\Delta_{k} = 0$ 对某个 $k < s + t$ 成立，则 $\Delta_{k-1}$ 与 $\Delta_{k+1}$ 符号相反（用 § 6 习题 1 a) 的方法），且数 s - t 等于

$$
\operatorname{sgn} \Delta_ {1} + \operatorname{sgn} \left(\Delta_ {1} \Delta_ {2}\right) + \dots + \operatorname{sgn} \left(\Delta_ {s + t - 1} \Delta_ {s + t}\right)
$$

（利用 § 6 的习题 2）。

## 解答

记 $r=s+t$、$\Delta_0=1$。因前 $r$ 阶主块非退化且秩为 $r$，其正交补是零型。对该主块逐次消元：从非零 $\Delta_j$ 出发，若 $\Delta_{j+1}\ne0$，新增的一维非退化块的值为 $\Delta_{j+1}/\Delta_j$，给 $s-t$ 贡献 $\operatorname{sgn}(\Delta_j\Delta_{j+1})$。

若 $\Delta_{j+1}=0$，条件迫使 $\Delta_{j+2}\ne0$。从前 $j$ 阶块取 Schur 补后的前二阶块形如 $\begin{pmatrix}0&b\\\bar b&c\end{pmatrix}$，且 $b\ne0$，其行列式为 $-b\bar b<0$。故 $\Delta_j$ 与 $\Delta_{j+2}$ 符号相反，而这个二维块的一正一负贡献为零，恰等于两个相邻乘积符号之和（两乘积均为零）。迭代至 $r$，得每个零 $\Delta_k$ 的邻项符号相反及题给公式。

---

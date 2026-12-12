## 题面

**第 10 题** ¶

a) 设 $\rho: A \to B$ 为 Noether 环之间的一个单射同态，使得 B 的子 A-模 $\mathrm{A}1_{B}$ 是一个直因子。证明若 B 是 Macaulay 环，则 A 也是。

（化为 A 是局部的情形，并通过对 $\mathrm{prof}_{\mathrm{A}}(\mathrm{B})$ 用归纳法推理，化为 $\mathrm{Ass}(\mathrm{B})$ 含有一个极大理想的情形。通过考虑 B 中 0 的准素分解，证明此时 B 同构于一个乘积，并对 B 的极大理想的个数用归纳法推理得出结论。

**b)** 设 B 为 Macaulay 环，G 为 B 的一个有限自同构群，其阶在 B 中可逆。证明 G 的不变量环是一个 Macaulay 环。

## 解答

**a)** 该断言缺少有限扩张等条件。取特征零域 $k$，令 $R=k[x,y,z]/(x^3+y^3+z^3)$，$B=R[s,t]$，以 $x,y,z$ 的次数为 $1$、$s,t$ 的次数为 $-1$。$B$ 是 Macaulay 超曲面，零度部分 $A=B_0$ 由 $sx,sy,sz,tx,ty,tz$ 生成，且投影到零度是 $A$-线性收缩。然而 $A$ 不 Macaulay。具体地，以 Segre 分次写 $A_d=R_d\otimes_k k[s,t]_d$，其射影概形是平面光滑三次曲线 $C$ 与 $\mathbf P^1$ 的乘积，极化为两个分次线丛的外积。$H^1(C,\mathcal O_C)=k$，所以 Künneth 给 $H^1(C\times\mathbf P^1,\mathcal O)=k$。用齐次生成元的 Čech 复形，$H^2_{\mathfrak m}(A)_0$ 就是此群。$A$ 维数三，这个非零局部上同调证明齐次极大理想处不 Macaulay。这一反例也见 [Singh 的讲义](https://math.utah.edu/~singh/publications/singh_iitb.pdf)。

补上 $B$ 有限于 $A$ 后，结论成立。局部化到 $A$ 及完备化保持分裂及所需 Macaulay 性。完备时 $B$ 分解为有限个局部因子。对收缩 $\pi$，各因子幂等元的 $\pi$ 值之和为 $1$，所以至少一值是单位；将收缩限制到此因子并除以这个值，仍给 $A$-线性收缩。该局部因子有限整且包含 $A$，故维数与 $A$ 相等。$A$ 的参数组在该因子也为参数，因而正则。通过收缩（对各段参数理想亦保持）它在 $A$ 上正则，所以 $A$ Macaulay。

**b)** Reynolds 平均给 $A=B^G$ 的 $A$-线性收缩。$A$ Noether，因为任一理想 $I$ 满足 $IB\cap A=I$，从而理想上升链可在 $B$ 中检验。扩张整；同一素理想上方的素点由 $G$ 可迁。局部化到 $A$ 的极大理想 $\mathfrak m$ 后，$B$ 各极大理想均在 $\mathfrak m$ 上方，且有相同高度。由整扩张的维数等式，最高高度为 $\dim A_\mathfrak m$，故每个局部因子都取这个维数。$A_\mathfrak m$ 的参数组在这些局部化皆为参数（整纤维维数零），所以在各处正则，进而在 $B$ 的相应半局部环上正则。借 Reynolds 收缩下降到 $A_\mathfrak m$，得其 Macaulay。

---

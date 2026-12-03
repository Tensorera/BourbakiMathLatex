## 题面

给出一个具有如下性质的环 A 的例子：在 A-模 $E = A^{2}$ 中，存在一个子模 F，使得，若 $j: F \to E$ 是典范单射，则 $\bigwedge^{2} j$ 恒为零，即使 $\bigwedge^{2} E$ 与 $\bigwedge^{2} F$ 都不化为 0（II，§4，习题 2）。

## 解答

取一个域 $k$，令 $A=k[\varepsilon]/(\varepsilon^2)$、$E=Ae_1\oplus Ae_2$，令 $F=\varepsilon A e_1\oplus\varepsilon A e_2$。由于 $\varepsilon$ 的零化理想就是 $(\varepsilon)$，$F$ 在 $A/(\varepsilon)=k$ 上是二维空间，以 $\varepsilon e_1,\varepsilon e_2$ 为基。它们的外积在 $\bigwedge_A^2F$ 中非零，因为经 $k$ 上的交错映射 $(x,y)\mapsto\det(x,y)$ 取值为 $1$。另一方面 $\bigwedge_A^2E$ 是以 $e_1\wedge e_2$ 为基的自由秩一模，而在其中

$$
j(\varepsilon e_1)\wedge j(\varepsilon e_2)=\varepsilon^2(e_1\wedge e_2)=0.
$$

由于 $\varepsilon e_1,\varepsilon e_2$ 也生成 $F$ 作为 $A$-模，此式已经表明 $\bigwedge^2j=0$。

---

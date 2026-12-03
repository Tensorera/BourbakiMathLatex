## 题面

设 $\Phi$ 是有限维向量空间 E 上的非退化 $\varepsilon$-埃尔米特半双线性型。若两个向量子空间 M、N° 中的一个包含另一个，则称 E 的向量子空间 M （关于 $\Phi$）与向量子空间 N 弱正交。

a) 证明关系“M 与 N 弱正交”是对称的。

b) 若 M 与 N 弱正交，则 $M^{0}$ 与 $N^{0}$ 弱正交。

c) 若 M 与 N 弱正交且 M ∩ N = {0}，则 M 与 N 正交。

## 解答

在有限维非退化 $\varepsilon$-Hermite 空间中，正交补反转包含且 $U^{00}=U$。

**a)** $M\subset N^0$ 等价于 $N\subset M^0$，而 $N^0\subset M$ 等价于 $M^0\subset N$。两情形合并即对称性。

**b)** 将任一原包含取正交补，得 $M^0$ 与 $N=(N^0)^0$ 可比较，正是两正交补弱正交。

**c)** 若 $M\subset N^0$ 则已正交。否则弱正交给出 $N^0\subset M$，且因 $M\cap N=0$ 得 $N^0\cap N=0$。由 $\dim N+\dim N^0=\dim E$，$E=N\oplus N^0$。将 $m\in M$ 分解为 $n+z$，$n\in N,z\in N^0\subset M$，则 $n\in M\cap N=0$，故 $m\in N^0$，仍得正交。

---

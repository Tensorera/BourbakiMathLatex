## 题面

给出交换环的一个同态 $\rho: \mathbf{A} \to \mathbf{B}$ 以及两个 A-模 E、F 的例子，使得典范同态（17）（第 3 号）既不是单射也不是满射（参见 §4，习题 2）。

## 解答

取 $A=\mathbf Z/4\mathbf Z$、$\mathfrak m=2A$、$B=A/\mathfrak m$，以商映射作 $\rho$。取 $E=B$（限制标量）和 $F=A$。由 $u\mapsto u(\overline 1)$，$\operatorname{Hom}_A(E,F)$ 等同于 $\{a:2a=0\}=\mathfrak m$，所以 (17) 的源是
$$
B\otimes_A\mathfrak m\simeq \mathfrak m/\mathfrak m^2=\mathfrak m\ne0.
$$
又 $B\otimes_A E$ 和 $B\otimes_A F$ 都同构于 $B$，故靶同构于 $\operatorname{Hom}_B(B,B)=B\ne0$。但对 $u\in\operatorname{Hom}_A(E,F)$，其所有值都在 $\mathfrak m$ 中，在 $B\otimes_A F\simeq B$ 中变为零，因此 $u$ 扩张的同态是零。整个 (17) 是零映射，既非单射也非满射。

---

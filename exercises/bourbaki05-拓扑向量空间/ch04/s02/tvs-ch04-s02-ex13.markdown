## 题面

设 $\mathbf{E}$ 是一个 Banach 空间，$\mathbf{M}$ 是 $\mathbf{E}$ 的一个闭向量子空间。证明：若 $\mathbf{M}$ 与 $\mathrm{E / M}$ 都是自反的，则 $\mathbf{E}$ 是自反的。

## 解答

令 $i:M\to E$、$q:E\to E/M$ 为包含和商映射。Hahn–Banach 给 $i':E'\to M'$ 满射，$\ker i'=M^\perp=\operatorname{im}q'$，且 $q'$ 是等距嵌入。取 $\Phi\in E''$。由 $(E/M)$ 自反，$q''\Phi=j_{E/M}(y)$，其中 $y\in E/M$。选 $x\in E$ 使 $qx=y$。则 $\Psi=\Phi-j_E(x)$ 消灭 $M^\perp$，因此在商 $E'/M^\perp\simeq M'$ 上定义有界线性型（Hahn–Banach 延拓给等距的商范数）。于是 $\Psi=i''(\eta)$ 对某个 $\eta\in M''$ 成立。$M$ 自反给 $\eta=j_M(m)$，所以 $\Phi=j_E(x+i(m))$。典范嵌入满射，$E$ 自反。

---

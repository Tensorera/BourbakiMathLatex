## 题面

**第 15 题**

设 K 为特征 0 的交换域，它包含所有单位根，并且存在 K 的 Galois 扩张，其 Galois 群不可解（例如参见《代数》第五章附录 I 第 1 节命题 2）。设 $\Omega$ 为 K 的一个代数闭包，并设 $\Omega_0$ 为满足下列条件的元素 $z \in \Omega$ 组成的集：由 $z$ 在 $\Omega$ 中生成的 K 的 Galois 扩张具有可解的 Galois 群。

**(a)** 证明 $\Omega_0$ 是 $\Omega$ 的一个异于 $\Omega$ 的子群（参见《代数》第五章 § 10 第 4 节定理 1）。

**(b)** 设 A 为 $\Omega[X]$ 的子环，由满足 $\mathrm{P}(0) \in \Omega_{0}$ 的多项式 P 组成。证明 A 不是整闭的，但在其分式域 $\Omega(X)$ 中，每个有某次幂属于 A 的元素本身属于 A。

## 解答

**(a)** 把 $\Omega_0$ 写成 $\Omega$ 中所有有限可解 Galois 扩张的并：元素产生的有限正规闭包可解，当且仅当它包含于这类扩张。若 $L_1,L_2$ 是两项，其合成域仍是有限 Galois 扩张，其群嵌入二者的群之积，故可解。由此 $\Omega_0$ 是子域，特别是加法子群。若 $M/K$ 是题给的有限 Galois 不可解扩张，取 $M$ 的本原元，它不属于 $\Omega_0$，故为真子域。若把题中的 Galois 扩张理解为可以无限，则此处所需条件是它有一个有限不可解 Galois 子扩张。

此外 $\Omega_0$ 在 $\Omega$ 中对开方封闭：若 $a^m\in\Omega_0$，取包含 $a^m$ 的有限可解 Galois 扩张 $L/K$。将 $a^m$ 的所有 $K$-共轭的一个 $m$ 次根加入 $L$。由于 $L$ 已含全部 $m$ 次单位根，所得 $M/L$ 为 Galois，且其群由在选定根上乘的单位根嵌入若干循环群之积，故交换。又 $M/K$ 正规、可分，所以是可解 Galois 扩张，并含 $a$。因此 $a\in\Omega_0$。

**(b)** 对任意 $a\in\Omega$ 有 $aX\in A$，故 $\operatorname{Frac}(A)=\Omega(X)$。任取 $a\in\Omega\setminus\Omega_0$，它代数于 $K$，因而以常数看整于 $A$，却不在 $A$，故 $A$ 不整闭。若 $f^m\in A$（$m>0$），则 $f$ 在 $\Omega[X]$ 上整，因后者整闭而 $f\in\Omega[X]$。此时 $f(0)^m\in\Omega_0$，按 (a) 得 $f(0)\in\Omega_0$，即 $f\in A$。

---

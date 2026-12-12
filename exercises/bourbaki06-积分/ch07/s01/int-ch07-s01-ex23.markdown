## 题面

设 G 为局部紧交换群，采用加法记号；μ 为 G 上的 Haar 测度，A、B 为两个可积子集。

**a)** a) 对每个 $s \in \mathbf{G}$，令

$$
\mathrm{A} ^ {\prime} = \sigma_ {s} (\mathrm{A}, \mathrm{B}) = \mathrm{A} \cup (\mathrm{B} + s), \quad \mathrm{B} ^ {\prime} = \tau_ {s} (\mathrm{A}, \mathrm{B}) = (\mathrm{A} - s) \cap \mathrm{B}.
$$

证明 $\mu (\mathrm{A}^{\prime}) + \mu (\mathrm{B}^{\prime}) = \mu (\mathrm{A}) + \mu (\mathrm{B})$ 且 $\mathrm{A}' + \mathrm{B}'\subset \mathrm{A} + \mathrm{B}$

**b)** 假设 0 属于 $\mathbf{A} \cap \mathbf{B}$。称 $(\mathbf{A}', \mathbf{B}')$（$\mathbf{G}$ 的可积子集）由 (A, B) 导出，如果存在元素的序列 $(s_k)_{1 \leqslant k \leqslant n}$，其元素属于 $\mathbf{G}$，和两个子集序列 $(\mathbf{A}_k)_{0 \leqslant k \leqslant n}$、$(\mathbf{B}_k)_{0 \leqslant k \leqslant n}$，它们属于 $\mathbf{G}$，使得 $\mathbf{A}_0 = \mathbf{A}$、$\mathbf{B}_0 = \mathbf{B}$、$\mathbf{A}_k = \sigma_{s_k}(\mathbf{A}_{k-1}, \mathbf{B}_{k-1})$、$\mathbf{B}_k = \tau_{s_k}(\mathbf{A}_{k-1}, \mathbf{B}_{k-1})$ 对 $1 \leqslant k \leqslant n$ 成立，$s_k \in \mathbf{A}_{k-1}$ 对 $1 \leqslant k \leqslant n$ 成立，且 $\mathbf{A}' = \mathbf{A}_n$、$\mathbf{B}' = \mathbf{B}_n$。证明存在一列有序对 $(\mathrm{E}_n, \mathrm{F}_n)$，使得 $\mathbf{E}_0 = \mathbf{A}$、$\mathbf{F}_0 = \mathbf{B}$、$(\mathrm{E}_{n+1}, \mathrm{F}_{n+1})$ 由 $(\mathrm{E}_n, \mathrm{F}_n)$ 导出，并且 $\mu((\mathrm{E}_n - s) \cap \mathrm{F}_n) \geqslant \mu(\mathrm{F}_{n+1}) - 2^{-n}$ 对每个 $n$ 和每个 $s \in \mathrm{E}_n$ 成立。置 $\mathbf{E}_{\infty} = \bigcup_{n} \mathbf{E}_n$、$\mathbf{F}_{\infty} = \bigcap_{n} \mathbf{F}_n$。证明对每个 $s \in \mathrm{E}_{\infty}$，

$$
\mu \big ((\mathrm{E} _ {\infty} - s) \cap \mathrm{F} _ {\infty} \big) = \mu (\mathrm{F} _ {\infty}).
$$

**c)** 假设 $\mu (\mathrm{F}_{\infty}) > 0$。证明函数

$$
f (s) = \mu \big ((\mathrm{E} _ {\infty} - s) \cap \mathrm{F} _ {\infty} \big)
$$

它只能取 0 和 $\mu(\mathrm{F}_{\infty})$ 这两个值；并且集合 C 由满足 $s \in G$ 且 $f(s) = \mu(\mathrm{F}_{\infty})$ 的点组成，既开又闭，满足 $\mu(C) = \mu(\mathrm{E}_{\infty})$，且是 $\mathrm{E}_{\infty}$ 的闭包（利用 Exer. 20 a) 和 b)）。另一方面，令 D 为满足 $s \in \mathrm{F}_{\infty}$ 且 $\mathrm{F}_{\infty}$ 与 $s$ 的每个邻域的交的测度为 $>0$ 的点所成的集合。证明 $\mu(D) = \mu(\mathrm{F}_{\infty})$，并且

$$
\mathbf {E} _ {\infty} + \mathbf {D} \subset \mathbf {C};
$$

由此推出 D 包含于 Exer. 22 所定义的子群 H(C)，且 H(C) 是 G 的紧开子群。最后证明 C + H(C) = C，$\mu(C) \geqslant \mu(A) + \mu(B) - \mu(H(C))$，以及 C ⊂ A + B（对每个 c ∈ C，考虑 E∞ ∩ (c - F∞) 的测度）。

**d)** 由 c) 推出，对于 G 的两个可积子集 A、B：或者 $\mu_{*}(A+B)\geqslant\mu(A)+\mu(B)$；或者存在 G 的一个紧开子群 H，使得 $A+B$ 包含 H 的一个陪集，此时 $\mu_{*}(A+B)\geqslant\mu(A)+\mu(B)-\mu(H)$。考虑 G 连通的情形。

## 解答

**(a)** 因 $(B'+s)=A\cap(B+s)$，对 $A$ 和 $B+s$ 用并交的测度恒等式即给总量相等。任取 $u\in A'$、$v\in B'$。若 $u\in A$ 则 $v\in B$；若 $u=b+s$ 且 $b\in B$，则 $v+s\in A$，所以 $u+v=(v+s)+b\in A+B$。这证包含关系。

**(b)** 已得 $E_n,F_n$ 时，在 $s\in E_n$ 中选 $s_n$，使 $\mu((E_n-s_n)\cap F_n)$ 不超过此量的下确界加 $2^{-n}$，再作一次题给变换。因 $s_n\in E_n$ 且 $0\in F_n$，两个新集仍含零；$E_n$ 递增、$F_n$ 递降。由选择得到要求的估计。两极限集仍可积，因为 $\mu(E_n)+\mu(F_n)=\mu(A)+\mu(B)<\infty$。且
\[
\mu(E_\infty)+\mu(F_\infty)=\mu(A)+\mu(B),\qquad
E_\infty+F_\infty\subset A+B .
\]
包含关系由 $F_\infty\subset F_n$ 对所有 $n$ 成立及 (a) 的逐步包含给出。

若 $s\in E_N$，则对 $n\ge N$，
\[
\mu(F_\infty\setminus(E_\infty-s))
\le \mu(F_n\setminus(E_n-s))
\le \mu(F_n)-\mu(F_{n+1})+2^{-n}\longrightarrow0.
\]
这即所求等式。

**(c)** 记 $E=E_\infty,\ F=F_\infty,\ m=\mu(F)>0$。由于 $0\in E$，(b) 在 $s=0$ 给 $\mu(E)\ge m>0$。对每个 $s\in E$，有 $s+t\in E$ 对几乎每个 $t\in F$ 成立。Fubini 易序后，对几乎每个 $t\in F$ 有 $s+t\in E$ 对几乎每个 $s\in E$ 成立。由 $\mu(E+t)=\mu(E)$，这意味着 $t\in H(E)$，这里 $H(E)$ 为第 22 题的群。故 $F$ 几乎处处包含于紧群 $H=H(E)$。$H$ 有正测度，由第 21 题开。

定义 $P(s)=\mu(H)^{-1}\int_H1_E(s+t)\,d\mu(t)$。它在 $H$ 的每个陪集上常值，$H$ 开故 $P$ 连续。对每个 $t\in H$，$1_E(s+t)=1_E(s)$ 几乎处处，故用 Fubini，$P=1_E$ 几乎处处。因每个非空开集有正测度，连续函数 $P$ 处处只取 $0,1$。令 $C_0=\{P=1\}$，它开闭、由 $H$ 陪集组成，且与 $E$ 只差一个零测集。结合 $F\subset H$ 几乎处处，对每个 $s$ 有
\[
f(s)=\int_F1_E(s+t)\,d\mu(t)
=\int_F1_{C_0}(s+t)\,d\mu(t)
=m\,1_{C_0}(s).
\]
故题定 $C=C_0$。又 (b) 给 $E\subset C$，且 $E$ 在 $C$ 中稠密（$C$ 任一非空相对开集有正测度），所以 $\overline E=C$，且 $\mu(C)=\mu(E)$。

设 $D$ 是题给 $F$ 中的支撑点集，它与 $F$ 只差零测集，因为 $1_F\mu$ 在其支撑外为零，而 $F$ 可积。又 $H$ 闭且 $F$ 在其外零测，所以 $D\subset H$。由于 $E\subset C$ 且 $C+H=C$，有 $E+D\subset C$。由 $C$ 与 $E$ 仅差零测集，$H(C)=H(E)=H$。总量公式于是给
\[
\mu(C)=\mu(A)+\mu(B)-m\ge\mu(A)+\mu(B)-\mu(H(C)).
\]
最后对任一 $c\in C$，$f(c)=m>0$，即 $F\cap(E-c)$ 非空；所以 $c+t\in E$ 对某 $t\in F$。为得到 $c\in E+F$，还需注意这里 $F$ 未必对称，但 $C$ 对 $H$ 饱和且 $F\subset H$ 几乎处处。于是 $\int_F1_E(c-t)\,d\mu(t)=\int_F1_C(c-t)\,d\mu(t)=m$，因为反演与平移保持零测集，而 $c-H\subset C$。故 $E\cap(c-F)$ 非空，给 $c\in E+F\subset A+B$。

**(d)** 对两非空可积集，分别平移后可假定含零。若 $\mu(F_\infty)=0$，则 $E_\infty$ 的测度就是两初始测度之和，且 $0\in F_\infty$ 使 $E_\infty\subset A+B$，得第一结论。若其测度正，则 (c) 的非空开闭集 $C$ 包含一个 $H(C)$ 陪集且含于 $A+B$。内正则性给 $\mu_*(A+B)\ge\mu(C)$，得第二结论。撤去平移不改变测度或陪集性质。若允许一个集合为空、另一个测度正，原字面结论须排除这一情形。

若 $G$ 连通，开子群只有 $G$ 本身。因此第二情形只可能在 $G$ 紧时发生，此时所含陪集就是 $G$，即 $A+B=G$。统一写成 $\mu_*(A+B)\ge\min(\mu(G),\mu(A)+\mu(B))$，非紧连通群只需第一项式子的和测度界。

---

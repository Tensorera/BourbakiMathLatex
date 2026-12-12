## 题面

设 E 和 F 为两个集合，设 f 为 E 到 F 的一个单射，并设 g 为 F 到 E 的一个映射。证明存在 E 的两个子集 A、B，使得 B = E - A，以及 F 的两个子集 A'、B'，使得 B' = F - A'，并且满足 A' = f(A) 且 B = g(B')。（设 R = E - g(F)，并令 h = g∘f；取 A 为 E 的满足 M ⊃ R ∪ h(M) 的那些子集 M 的交集。）

## 解答

对 $M\subseteq E$，定义
$$
T(M)=E\setminus g(F\setminus f(M)).
$$
若 $M\subseteq N$，则 $F\setminus f(N)\subseteq F\setminus f(M)$，再取像和补集得到 $T(M)\subseteq T(N)$，故 $T$ 递增。令 $A$ 为所有满足 $T(M)\subseteq M$ 的 $M$ 的交，这族包含 $E$。对每个这样的 $M$，$T(A)\subseteq T(M)\subseteq M$，所以 $T(A)\subseteq A$。再用递增性，$T(T(A))\subseteq T(A)$，故 $T(A)$ 也是该族的一个成员。由交的定义得到 $A\subseteq T(A)$，于是 $A=T(A)$。令 $B=E\setminus A$、$A'=f(A)$、$B'=F\setminus A'$，不动点等式正好给出 $B=g(B')$。

题面提示的交集在 $g$ 任意时未必就是所求的 $A$。例如 $E=\{a,b\}$、$F=\{0,1,2\}$，$f(a)=0,f(b)=1$，而 $g$ 恒为 $b$。提示中的 $R=\{a\}$，$g(f(a))=b$，故提示交集为 $E$。此时 $B$ 为空，却有 $B'=\{2\}$、$g(B')=\{b\}$。上面的算子方法给出结论，且不要求 $g$ 为单射。

---

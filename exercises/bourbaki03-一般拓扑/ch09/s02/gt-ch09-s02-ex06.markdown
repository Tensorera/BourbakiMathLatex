## 题面

§ 设 X 是一个度量空间。若 A 与 B 是 X 的两个非空子集，令

$$
\rho (\mathrm{A}, \mathrm{B}) = \sup _ {x \in \mathbf {A}} d (x, \mathrm{B}) \quad \text { and } \quad \sigma (\mathrm{A}, \mathrm{B}) = \sup \left(\rho (\mathrm{A}, \mathrm{B}), \rho (\mathrm{B}, \mathrm{A})\right);
$$

又令 $\sigma(\emptyset, \emptyset) = 0$ ，$\sigma(\emptyset, A) = \sigma(A, \emptyset) = +\infty$ （$A$ 为 $X$ 中任意非空子集）。证明 $\sigma$ 是集合 $\mathfrak{P}(X)$ （即 $X$ 的全体子集组成的集合）上的一个伪度量，且由 $\sigma$ 定义的一致结构与按第 II 章，§ 1，习题 5 的程序由 $X$ 的一致结构构造出的一致结构相重合。

假设 X 是有界的。此时 $\sigma$ 是集合 $\mathfrak{F}(\mathbf{X})$ （X 的非空闭子集全体）上的一个度量。此外若 X 还是完备的，证明 $\mathfrak{F}(\mathbf{X})$ 是一个完备度量空间[设 $\Phi$ 是 $\mathfrak{F}(\mathbf{X})$ 上的一个柯西滤子；对每个集 $\mathcal{X} \in \Phi$ ，令 $S(\mathcal{X})$ 表示属于 $\mathcal{X}$ 的那些 X 的子集 A 的并集；证明诸集 $S(\mathcal{X})$ 当 $\mathcal{X}$ 跑遍 $\Phi$ 时构成 X 上的一个滤子基，该滤子基具有一个非空的聚点集 C，且 $\Phi$ 收敛于 C]。

## 解答

对非空集 $A,B,C$，逐点用三角不等式并在 $B$ 中取近似最小距离点，得
\[
d(x,C)\le d(x,B)+\rho(B,C)\quad (x\in A).
\]
取上确界得到 $\rho(A,C)\le\rho(A,B)+\rho(B,C)$，再对称化得到 $\sigma$ 的三角不等式。空集的约定也满足此不等式。因此 $\sigma$ 是容许 $+\infty$ 的伪度量。对开围域 $V_\epsilon=\{d<\epsilon\}$，$\sigma(A,B)<\epsilon$ 蕴含 $A\subset V_\epsilon(B)$、$B\subset V_\epsilon(A)$，后两式蕴含 $\sigma(A,B)\le\epsilon$。用更小半径可见生成的正是第 II 章所述一致结构。非空闭集间 $\sigma(A,B)=0$ 蕴含彼此包含，且 $X$ 有界时取值有限，故为度量。

现在设 $X$ 完备。取 $\mathfrak F(X)$ 的柯西序列，并抽取子序列 $(A_n)$，使 $\sigma(A_n,A_{n+1})<2^{-n}$。函数 $u_n=d(\cdot,A_n)$ 的一致距离满足 $\|u_n-u_m\|_\infty\le\sigma(A_n,A_m)$，故一致收敛于连续非负函数 $u$。令 $C=\{u=0\}$。从任意 $a_n\in A_n$ 递归选 $a_{k+1}\in A_{k+1}$ 使 $d(a_k,a_{k+1})<2^{-k}$。此柯西序列在 $X$ 中收敛到 $a$，且 $u(a)=0$，因为 $u_k(a_k)=0$、$u_k\to u$ 一致且 $u$ 连续。因此 $C$ 非空，且 $\rho(A_n,C)\le\sum_{k\ge n}2^{-k}$。另一方面，$\rho(C,A_n)\le\|u_n-u\|_\infty\to0$。故抽取的子序列收敛于闭集 $C$，整个原柯西序列也收敛。这证明完备性。

---

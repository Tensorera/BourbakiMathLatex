## 题面

设 X 是正规空间，g（相应地，f）是 X 上的上（相应地，下）半连续函数，满足 $g \leqslant f$ 。证明 X 上存在连续实值函数 h，使得 $g \leqslant h \leqslant f$ 。[化归到 f 与 g 取值于 [0, 1] 的情形。对每个二进数 $r \in [0, 1]$ ，设 $\mathrm{F}(r)$ [相应地，$\mathrm{G}(r)$ ] 为由所有 $x \in X$ （满足 $f(x) \leqslant r$ ，相应地，$g(x) < r$ ）组成的集。用归纳法定义开集的一个族 $\mathrm{U}(r)$ （r 跑遍含于 [0, 1] 的二进数所成的集），使得当 $r < r'$ 时有 $\mathrm{F}(r) \subset \mathrm{U}(r')$ 、$\overline{\mathrm{U}(r)} \subset \mathrm{U}(r')$ 与 $\overline{\mathrm{U}(r)} \subset \mathrm{G}(r')$ ，办法是模仿第 1 号的定理 1 的证明；然后像定理 1 那样完成证明。]

{}

## 解答

先设 $0\le g\le f\le1$。给定 $\epsilon>0$，取正整数 $N$ 使 $2/N<\epsilon$。对 $i=1,\ldots,N$，两个集合 $\{g\ge(i+1)/N\}$ 和 $\{f\le i/N\}$ 分别因上、下半连续而闭，且不交。由正规性取连续 $v_i:X\to[0,1]$，在前者为一、在后者为零。令 $u=N^{-1}\sum_i v_i$。只有 $i/N<f(x)$ 的项在 $x$ 可能非零，因此 $u(x)\le f(x)$。而满足 $(i+1)/N\le g(x)$ 的项均等于一，故 $u(x)\ge g(x)-2/N$。于是
\[
g-\epsilon\le u\le f.
\]

取 $\epsilon_n=2^{-n}$。先取上述 $u_1$，已取 $u_n$ 后，令
\[
g_n=\max(g,u_n-\epsilon_n),\qquad f_n=\min(f,u_n+\epsilon_n).
\]
由 $g-\epsilon_n\le u_n\le f$，有 $0\le g_n\le f_n\le1$，并各自具有所需的上、下半连续性。对 $(g_n,f_n)$ 使用上述构造得 $g_n-\epsilon_{n+1}\le u_{n+1}\le f_n$。于是仍有 $g-\epsilon_{n+1}\le u_{n+1}\le f$，且
\[
|u_{n+1}-u_n|\le\epsilon_n+\epsilon_{n+1}.
\]
右边可和，故 $u_n$ 一致收敛到连续 $h$。令 $n\to\infty$ 得 $g\le h\le f$。

对一般有限实值 $g,f$，以严格递增同胚 $\mathbb R\to]0,1[$ 变换它们后应用前述结果。得到的中间函数逐点夹在两个取值于 $]0,1[$ 的函数间，故也取值于该开区间，再作逆换元即得连续实值 $h$。

---

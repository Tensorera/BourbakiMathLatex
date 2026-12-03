## 题面

设 A 为交换环，n 为整数 $\geqslant2$ ，使得对所有 $a\in A$ ，方程 nx=a 有解 $x\in A$ 。设 m 为整数 $\geqslant1$ ，u 为 A[X] 中形如 $X^{mn}+f(X)$ 的多项式，其中 f 的次数 $\leqslant mn-1$ ；证明存在多项式 $v\in A[X]$ （形如 $X^{m}+w$ ，其中 w 的次数 $\leqslant m-1$ ），使得 $u-v^{n}$ 为零或次数 $<m(n-1)$ 。

## 解答

设 $v=X^m+c_1X^{m-1}+\cdots+c_m$。对 $1\leqslant j\leqslant m$，比较 $v^n$ 中 $X^{mn-j}$ 的系数。凡使用 $c_j$ 的项，必须在一个因子中取 $c_jX^{m-j}$，而其余因子取最高次项，否则降次超过 $j$。因此此系数是 $nc_j$ 加上仅依赖于 $c_1,\ldots,c_{j-1}$ 的已知项。

从 $j=1$ 到 $m$ 依次选择 $c_j$。由乘以 $n$ 的映射满射，每一步都可以使该系数等于 $u$ 的对应系数。最高次项本来都为 $X^{mn}$，故 $u-v^n$ 在次数 $mn,mn-1,\ldots,mn-m$ 上的系数全消去。于是它或者为零，或者次数小于 $mn-m=m(n-1)$。

---

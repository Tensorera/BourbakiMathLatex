## 题面

**第 2 题**

令 E 为满足 $\mathrm{P}(\mathrm{E})=\{0\}$ 的双代数，并令 $(\mathrm{E}_{n})_{n\geqslant0}$ 为与其双代数结构相容的 E 的一个滤子。证明对 n 作归纳可得，对所有 $E_{n}^{+}=\{0\}$ 有 $n\geqslant0$，并由此推出 $E^{+}=\{0\}$，即 E 退化为 K。

## 解答

相容滤子的定义给出 $E_0=K1$，所以 $E_0^+=0$。设此前各阶的 $E_i^+$ 都为零。对 $x\in E_n^+$，令 $c^+(x)=c(x)-x\otimes1-1\otimes x$。相容性以及在每一因子施加投影 $y\mapsto y-\varepsilon(y)1$，给出
$$
c^+(x)\in\sum_{\substack{i+j=n\\i,j\ge 1}}\operatorname{Im}(E_i^+\otimes E_j^+\to E\otimes E).
$$
右端为零，因为 $i,j<n$。于是 $x\in P(E)=0$。归纳及滤子的穷尽性给出 $E^+=0$，而 $E=K1\oplus E^+$，故 $E=K1$。

---

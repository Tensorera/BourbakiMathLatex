## 题面

设 $(u_{n})$ 是有限实数的序列，$(\varepsilon_{n})$ 是数 $\geqslant 0$ 的序列，满足 $\lim_{n\to \infty}\varepsilon_n = 0$ ，且 $u_{n + 1}\geqslant u_n - \varepsilon_n$ 对一切整数 $n\geqslant 0$ 成立。令 $a = \liminf_{n\to \infty}u_n$ ， $b = \limsup_{n\to \infty}u_n$ ；试证：序列 $(u_{n})$ 的聚点所成之集是区间 $[a,b]$ 。

## 解答

扩充实线紧，$a,b$ 分别是最小和最大聚值，所以它们是聚点，且其他聚点只能在 $[a,b]$。若 $a<b$，固定其中一个有限内点 $c$。有任意晚的项 $>c$，也有任意晚的项 $<c$。从任意晚的一个 $>c$ 项起，到随后第一次 $u_j\le c$，则 $u_{j-1}>c$，并由假设有
\[
c-\varepsilon_{j-1}<u_j\le c.
\]
可反复使这些 $j$ 趋于无穷，由 $\varepsilon_{j-1}\to0$ 得一列子项趋于 $c$。故所有内点也都是聚点。若 $a=b$，端点论证已足够。

---

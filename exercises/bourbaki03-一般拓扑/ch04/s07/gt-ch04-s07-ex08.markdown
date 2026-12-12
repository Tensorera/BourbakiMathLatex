## 题面

试证：若 $m$ 是一个整数 $> 0$ ，则 $\sum_{n \geqslant 1, n \neq m} \frac{1}{m^2 - n^2} = -\frac{3}{4m^2}$ （把有理分式 $\frac{1}{m^2 - x^2}$ 表示为部分分式之和）。

## 解答

记 $H_j=\sum_{k=1}^j1/k$ 和 $H_0=0$。由
\[
\frac1{m^2-n^2}=\frac1{2m}\left(\frac1{m-n}+\frac1{m+n}\right),
\]
对 $1\le n\le N$、$n\ne m$ 求和（$N>m$），结果为
\[
\frac1{2m}\left(H_{m-1}-H_{N-m}+H_{N+m}-H_m-\frac1{2m}\right).
\]
$H_{N+m}-H_{N-m}\to0$，$H_m-H_{m-1}=1/m$，故极限为 $-3/(4m^2)$。

---

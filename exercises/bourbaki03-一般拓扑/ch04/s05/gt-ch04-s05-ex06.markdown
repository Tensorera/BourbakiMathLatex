## 题面

设 $X_{1}$ （相应地 $X_{2}$ ）是由滤子 $F_{1}$ （相应地 $F_{2}$ ）滤子化的集合，f 是定义在 $X_{1} \times X_{2}$ 上的实值函数。试用例子证明：三个数 $\limsup_{\mathfrak{F}_{i} \times \mathfrak{F}_{2}} f(x_{1}, x_{2})$ ， $\limsup_{\mathfrak{F}_{i}} (\limsup_{\mathfrak{F}_{2}} f(x_{1}, x_{2}))$ ， $\limsup_{\mathfrak{F}_{i}} (\limsup_{\mathfrak{F}_{i}} f(x_{1}, x_{2}))$ 一般是不同的。

## 解答

两边都取 $\mathbb N$ 和余有限滤子，令
\[
f(m,n)=
\begin{cases}
0&m<n,\\
2&m=n,\\
1&m>n .
\end{cases}
\]
每个滤子矩形都遇对角线，所以乘积滤子的上极限为 $2$。对固定 $m$，$n$ 终将大于 $m$，故先对第二变量取上极限得恒为 $0$；反过来，先对第一变量取上极限得恒为 $1$。于是三个数分别是 $2,0,1$。原题最后一个迭代式的先后滤子据此应分别是 $\mathcal F_1,\mathcal F_2$。

---

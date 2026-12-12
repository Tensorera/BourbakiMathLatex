## 题面

¶ 设 $\omega$ 是有理数域 $\mathbf{Q}$ 上的一个绝对值。a) 证明 $\omega$ 由它在素数处的值唯一确定。b) 若存在一个素数 $p$ 使 $\omega(p) \leqslant 1$ ，证明 $\omega(q) \leqslant 1$ 对每个其他素数 $q$ 成立[给出 $\omega(q^n)$ 的一个上界，办法是把 $q^n$ 写成以 $p$ 为基的尺度，然后令 $n \to \infty$ ]。

c) 若存在一个素数 p 使 $\omega(p) < 1$ ，证明 $\omega(q) = 1$ 对每个其他素数 q 成立[利用如下事实证明不可能有 $\omega(q) < 1$ ：对每个整数 n > 0，存在两个有理整数 r 与 s 使得 $1 = rp^{n} + sq^{n}$ ] 。由此证明 $\omega$ 此时是一个等价于 Q 上的 p 进绝对值的绝对值。d) 若对每个素数 p 有 $\omega(p) > 1$ ，证明对任意两个素数 p 与 q，有

$$
\frac {\log \omega (p)}{\log p} = \frac {\log \omega (q)}{\log q}
$$

[方法与 $b$ 中相同]。由此证明在此情形 $\omega(x) = |x|^{\rho}$ 对某个 $\rho \leqslant 1$ 成立。

## 解答

**a)** 对 $x\in\mathbb Q^\times$，由唯一分解写 $x=\pm\prod_p p^{v_p(x)}$，其中仅有限个指数非零。因为 $\omega(-1)=1$，故 $\omega(x)=\prod_p\omega(p)^{v_p(x)}$。

**b)** 若 $\omega(p)\le1$，把 $q^n=\sum_{j=0}^{m_n}a_jp^j$ 写成 $p$ 进制，$0\le a_j<p$，$m_n\le n\log q/\log p$，且 $\omega(a_j)\le a_j\le p-1$。所以 $\omega(q)^n\le (p-1)(m_n+1)$，取 $n$ 次根并令 $n\to\infty$ 得 $\omega(q)\le1$。

**c)** 据 b) 与 a)，任意有理整数 $r$ 都有 $\omega(r)\le1$。若 $\omega(p),\omega(q)$ 同小于一，利用 Bézout 等式 $1=r_np^n+s_nq^n$ 得 $1\le\omega(p)^n+\omega(q)^n\to0$，矛盾。故除 $p$ 外素数取值皆为一，a) 给出 $\omega(x)=|x|_p^\rho$，其中 $\rho=-\log\omega(p)/\log p>0$。

**d)** 同 b) 展开 $q^n$，此时 $\omega(p)>1$，所以
\[
\omega(q)^n\le(p-1)\sum_{j=0}^{m_n}\omega(p)^j\le C_p\omega(p)^{m_n},
\]
其中 $C_p=(p-1)\omega(p)/(\omega(p)-1)$ 与 $n$ 无关。取对数除以 $n\log q$ 再取极限，得 $\log\omega(q)/\log q\le\log\omega(p)/\log p$。交换 $p,q$ 得等号。设共同值为 $\rho>0$，则 a) 给出 $\omega(x)=|x|^\rho$。又 $\omega(2)\le2$，故 $\rho\le1$。若所有素数值均为一，则 a) 给出平凡绝对值。

---

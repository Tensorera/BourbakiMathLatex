## 题面

我们沿用上一习题的记号。

设 $f$ 为属于 $\mathcal{L}^2 (\mathrm{G})$ 的连续正定型函数。

**a)** 存在 [0,1] 上多项式函数的递增序列 $(p_{n})_{n\in\mathbf{N}}$ ，它在 [0,1] 上一致收敛于函数 $t\mapsto\sqrt{t}$ 。

**b)** 假设 $f$ 是清醒的，且 $0 \leqslant f \leqslant 1$ （在 $\mathcal{L}(\mathrm{L}^2(\mathrm{G}))$ 中）。存在序列 $(h_n)$ （在 $\mathcal{L}^2(\mathrm{G})$ 中），满足下列条件：

**(i)** 每个 $h_n$ 都是清醒的且是正定型的；

**(ii)** 函数 $h_{n+1} - h_n$ 对所有 $n \in \mathbf{N}$ 是正定型的；

**(iii)** 自同态 $\varrho(h_n)$ 两两交换；

**(iv)** 有 $\varrho(h_n)^2 \leqslant \varrho(f)$ （对所有 $n$ ）。

**c)** 序列 $(h_n)_{n\in \mathbf{N}}$ 在 $\mathcal{L}^2 (\mathrm{G})$ 中收敛；若 $h$ 是 $(h_n)$ 的一个极限，则 $h$ 是正定型且清醒的，并满足 $\varrho (h)^2 = \varrho (f)$ ；我们有 $f = h*h$ 。

**d)** 我们不再假设 $f$ 是清醒的。对 $t \in \mathbf{R}$ ，用 $p_t$ 表示部分自伴算子 $\varrho(f)$ 的由 $[- \infty, t]$ 定义的谱投影。我们有 $p_t \circ \boldsymbol{\gamma}(g) = \boldsymbol{\gamma}(g) \circ p_t$ 对所有 $t \in \mathbf{R}$ 与 $g \in G$ 成立。

**e)** 对 $t \in \mathbf{R}$ ，令 $f_t = p_t(f)$ ；它是 $\mathrm{L}^2(\mathrm{G})$ 中某个连续正定的清醒函数（属于 $\mathcal{L}^2(\mathrm{G})$ ）的类。（验证 $\gamma(\varphi)f_t = \varrho(f)p_t(g)$ 对 $g \in \mathcal{H}(\mathrm{G})$ 成立，由此推出 $\varrho(f_t) = \varrho(f) \circ p_t$ ，再应用习题 20 的结果。）

**f)** 存在 $h \in \mathcal{L}^2(\mathrm{G})$ ，使得 $f = h * h$ 。（考虑 $f_n = p_n(f)$ （$n \in \mathbf{N}$ ），并应用部分 $c$ 。）

## 解答

**(a)** 写 $(1-u)^{1/2}=1-\sum_{j\ge1}c_j u^j$，其中二项式系数给 $c_j>0$。令 $u\uparrow1$ 可知 $\sum_j c_j=1$。故
$$
p_n(t)=\sum_{j=1}^n c_j[1-(1-t)^j]
$$
满足 $p_n(0)=0$，在 $[0,1]$ 上递增至 $\sqrt t$，且一致误差至多 $\sum_{j>n}c_j$。

**(b)** 题中算子不等式指 $0\le T=\varrho(f)\le I$。写 $p_n(t)=tq_n(t)$，定义 $h_n=q_n(T)f$。因 $T$ 和左平移交换，对 $k\in\mathcal K(G)$ 有
$$
\lambda(k)h_n=q_n(T)\lambda(k)f=p_n(T)k.
$$
由第 21 题 (b)，$\varrho(h_n)=p_n(T)$。不等式 $0\le p_n\le p_{n+1}\le\sqrt t$ 和算子函数演算给出四个条件。

**(c)** 以下使用 (b) 所构造的序列；仅凭列出的四个不等式不能保证所需平方等式，例如零序列也满足这四项。令 $w_n=h_n*h_n$，由上一题 (e)，它连续正定、清醒且 $\varrho(w_n)=p_n(T)^2$。由上一题 (b) 和第 20 题 (b)，$f-w_n$ 连续正定，因而
$$
\|h_n\|_2^2=w_n(e)\le f(e).
$$
上一题 (g) 给 $h_n\to h$ 于 $L^2$。对测试函数 $k$，取等式 $\lambda(k)h_n=p_n(T)k$ 的极限，得 $\lambda(k)h=\sqrt T\,k$，所以 $h$ 正定型且清醒。上一题 (e) 给 $\varrho(h*h)=T$，上一题 (c) 给 $f=h*h$ 在 $L^2$ 中相等，而两边连续，故处处相等。对任意有界正算子 $T$，可先将 $f$ 除以 $\max(1,\|T\|)$ 再按平方根比例还原。

**(d)** 对一般 $T=\varrho(f)$，上一题 (d) 给 $\lambda(s)T\lambda(s)^{-1}=T$，由谱测度唯一性 $\lambda(s)p_t=p_t\lambda(s)$。

**(e)** 因 $p_t$ 和左平移（因而也和 $\lambda(k)$）交换，对 $k\in\mathcal K(G)$，
$$
\lambda(k)f_t=p_t\lambda(k)f=p_tTk=Tp_tk.
$$
谱定理给 $Tp_t$ 有界正，故 $f_t$ 清醒、正定型。$f-f_t$ 的测试算子为 $T-Tp_t$ 在测试函数上的限制，其二次型正，故由上一题证明开头的积分恒等式知 $f-f_t$ 正定型。第 20 题 (f) 给出 $f_t$ 的连续正定代表。

**(f)** 取 $f_n=p_n(f)$，这里 $p_n$ 指 $(-\infty,n]$ 的谱投影。由 (c) 的有界情形，$f_n=h_n*h_n$，其中 $h_n$ 清醒且其算子是 $\sqrt{Tp_n}$，并有 $\|h_n\|_2^2=f_n(e)\le f(e)$。这些算子是同一 $T$ 的递增非负函数，故 $h_{n+1}-h_n$ 正定型，且算子两两交换。上一题 (g) 给 $h_n\to h$ 于 $L^2$。测试二次型取极限表明 $h$ 正定型。由上一题 (d) 的卷积公式，
$$
\|h_n*h_n-h*h\|_\infty
\le(\|h_n\|_2+\|h\|_2)\|h_n-h\|_2\longrightarrow0.
$$
另一方面 $p_n f\to f$ 于 $L^2$。两个极限在局部几乎处处意义下相等，因双方连续而处处相等。

---

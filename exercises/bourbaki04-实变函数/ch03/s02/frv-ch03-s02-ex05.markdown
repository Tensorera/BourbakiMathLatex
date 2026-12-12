## 题面

¶ 试证：$\pi$ 是无理数，方法如下：若 $\pi = p/q$ （ $p$ 与 $q$ 为整数），则令 $f(x) = (x(\pi - x))^n / n!$ 后，积分 $q^n \int_0^\pi f(x) \sin x dx$ 将是一个整数 $>0$ （利用 $n + 1$ 阶分部积分公式）；但试证另一方面，$q^n \int_0^\pi f(x) \sin x dx$ 当 $n$ 趋于 $+\infty$ 时趋于 0 。

## 解答

反设 $\pi=p/q$，其中 $p,q$ 为正整数。写
$$
f(x)=\sum_{j=0}^n\binom nj\frac{(-1)^j\pi^{n-j}}{n!}x^{n+j}.
$$
于是 $q^nf^{(k)}(0)$ 对所有 $k$ 都是整数。对 $k=n+j$，它等于 $\binom nj(-1)^j p^{n-j}q^j(n+j)!/n!$；其余 $k$ 为零。又 $f(\pi-x)=f(x)$，所以 $q^n f^{(k)}(\pi)$ 也为整数。

每作两次分部积分就有
$$
\int_0^\pi h(x)\sin x\,dx=h(0)+h(\pi)-\int_0^\pi h''(x)\sin x\,dx.
$$
依次取 $h=f,f'',\ldots$，直到导数超过 $2n$，可见 $q^n\int_0^\pi f(x)\sin x\,dx$ 为整数。它严格为正，又因 $x(\pi-x)\le\pi^2/4$ 而至多为 $\pi(q\pi^2/4)^n/n!$，后者趋于零。这与正整数性矛盾。

---

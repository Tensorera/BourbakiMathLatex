## 题面

**a)** 设 $\Lambda : t \mapsto \lambda_t$ 是 T 到 $\mathcal{M}_{+}(X)$ 中的一个标量本质可积映射，且 $\nu = \int \lambda_t d\mu(t)$ 。证明对每个下半连续函数 $f \geqslant 0$ （定义在 $X$ 上），

$$
\int^ {\bullet} f (x) d \nu (x) \leqslant \int^ {\bullet} d \mu (t) \int^ {\bullet} f (x) d \lambda_ {t} (x).
$$

**b)** 设 $\Lambda$ 是 $\mu$ -预适宜的，用 $\mu'$ 表示一个正测度 $\leqslant \mu$ ，并写 $\mu = \mu' + \mu''$ 、$\nu' = \int \lambda_t d\mu'(t)$ 。由 $a$ ) 推出，对每个下半连续函数 $f \geqslant 0$ （$\nu$ -可积的），

$$
\int^ {\bullet} f (x) d \nu^ {\prime} (x) = \int^ {\bullet} d \mu^ {\prime} (t) \int^ {\bullet} f (x) d \lambda_ {t} (x).
$$

把这一结果推广到下半连续函数 $f \geqslant 0$ （$\nu$ -适度的）。由此推出，若 $\nu$ 是一个适度测度（特别地，若 X 在无穷远处可数），则 $\Lambda$ 是 $\mu$ -适宜的。

## 解答

**(a)** 若 \(0\le g\le f\) 且 \(g\in\mathcal K(X)\)，则
\[
 \nu(g)=\int\lambda_t(g)\,d\mu(t)
 \le\int^\bullet \lambda_t^\bullet(f)\,d\mu(t).
\]
因 \(f\) 下半连续，左侧对这种 \(g\) 的上确界即 \(\nu^\bullet(f)\)，故得不等式。这里不需要右端的被积函数预先可测。

**(b)** 记 \(h(t)=\lambda_t^\bullet(f)\)，\(\nu''=\int\lambda_t\,d\mu''(t)\)。预适宜保证 \(h\) 对 \(\mu\) 可测，故对两子测度也可测，且
\[
 \nu'^\bullet(f)+\nu''^\bullet(f)=\nu^\bullet(f)
 =\mu^\bullet(h)=\mu'^\bullet(h)+\mu''^\bullet(h).
\]
由 (a)，左边各项分别不超过对应的右端项。若 \(f\) 对 \(\nu\) 可积，这些数有限，故各项相等，特别是所求等式。

若 \(f\ge0\) 下半连续且 \(\nu\)-适度，取可积开集 \(O_n\) 使其并覆盖 \(\{f>0\}\)。令 \(f_n=\min(f,n)1_{\bigcup_{j\le n}O_j}\)。这是递增的非负下半连续可积函数列，趋于 \(f\)。利用本质上积分的单调收敛性分别对内外层取极限，等式延伸到 \(f\)。若 \(\nu\) 本身适度，则一切 \(f\) 都适度，故对每个 \(\mu'\le\mu\) 都得预适宜，亦即 \(\mu\)-适宜。

---

## 题面

¶ 设 $(u_n)$ 是有限实数的一个序列。对集合 N 的每个置换 $\sigma$ ，令

$$
r (n) = | \sigma (n) - n |. \sup _ {m \geqslant n} | u _ {m} |.
$$

a) 若通项为 $u_n$ 的级数收敛，且 $\lim_{n \to \infty} r(n) = 0$ ，试证：通项为 $v_n = u_{\sigma(n)}$ 的级数收敛到同一个和。[考察差 $\sum_{k=0}^{n} v_k - \sum_{k=0}^{n} u_k$ （对大的 $n$ 值），且若 $h$ 是最小的整数 $\leqslant n$ （它满足 $\sigma(h) > n$ ），注意在这个差中，两个和的每一个里至多有 $\sigma(h) - h$ 项不被消去]。

b) 设通项为 $u_n$ 的级数收敛。试给出一个置换 $\sigma$ 的例子，使得 $\lim_{n \to \infty} r(n) = 0$ ，但不满足第三章，§ 5，习题 6 a) 的判别法。[定义一族两两不相交的区间 $I_k = [n_k - 2k, n_k + 2k]$ （在 $N$ 中），并取 $\sigma$ 使得 $\sigma(n) = n$ 每当 $n$ 不属于任何 $I_k$ 时成立，且 $\sigma(n_k - 2j) = n_k + 2j$ ， $\sigma(n_k + 2j) = n_k - 2j$ 对一切 $k$ 与 $0 \leqslant j \leqslant k$ 成立。]

## 解答

---

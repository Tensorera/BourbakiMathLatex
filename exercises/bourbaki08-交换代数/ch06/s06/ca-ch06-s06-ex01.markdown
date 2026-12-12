## 题面

**第 1 题** ¶

p-进域  的每个元素 z 都可唯一写成 $Q_{p}$，其中 $p^{h}\sum_{k=0}^{\infty}c_{k}p^{k}$、$h\in Z$，且对所有 $c_{0}\neq0$ 有 （z 的“p-进展开”）。$0\leqslant c_{k}<p$$k\geqslant0$（z 的“p-进展开”）。

**(a)** 证明  的充要条件是存在两个整数 $z \in \mathbf{Q}$，使得对所有 $m \geqslant 0, n \geqslant 1$ 都有 。（注意，若 $c_{k+n} = c_k$，其中 b 不被 p 整除，则$k \geqslant m$$z = a / b \in \mathbf{Q}$$b$$p$，其中 b 不被 p 整除，则

$$
a - b \sum_ {k = 0} ^ {n} c _ {k} p ^ {k} = a _ {n + 1} p ^ {n + 1}
$$

其中 $a_{n+1}$ 为整数，且序列 $|a_k|$（通常绝对值）有界。）

**(b)** 假设满足  的整数 k 的递增序列  满足 $(k_n)$。证明 z 在 $k$$c_k \neq 0$$\limsup_{n \to \infty} (k_{n+1}/k_n) = +\infty$ 上超越。（对 $z$$\mathbf{Q}$，令 $x \in \mathbf{Q}$ 与 $|x|$ 分别表示通常绝对值与 p-进绝对值。假设 $|x|_p$ 是满足 $p$$\mathrm{P} \in \mathbf{Z}[\mathrm{X}]$ 的不可约多项式；若 $\mathrm{P}(z) = 0$，使用 Taylor 公式证明 $z_n = p^n \sum_{k=0}^{\infty} c_k p^k$ 随 n 趋于 $|\mathrm{P}(z_n)/(z - z_n)|_p$ 时趋于一个  的极限；然后考虑通常绝对值 $\neq 0$，从假设得到矛盾。）$n$$+\infty$$|\mathrm{P}(z_n)|$，从假设得到矛盾。）

## 解答

只需证明 $z\ne0$ 的情形（$0$ 可单记为全零展开），乘以 $p^{-h}$ 后可假设 $h=0$。

**(a)** 若 $z=a/b$，其中 $a,b\in\mathbb Z$、$p\nmid b$，记 $s_n=\sum_{k<n}c_kp^k$、$r_n=(a-bs_n)/p^n\in\mathbb Z$。有 $|r_n|\le |a|+|b|$，因为 $0\le s_n<p^n$。而 $c_n$ 是 $0,\ldots,p-1$ 中使 $r_n-bc_n\equiv0\pmod p$ 的唯一元，且 $r_{n+1}=(r_n-bc_n)/p$。故有界整数状态的确定性迭代最终周期，数字也最终周期。反之，若从 $m$ 起有周期 $n$，则尾和为
\[
p^m\,\frac{\sum_{j=0}^{n-1}c_{m+j}p^j}{1-p^n},
\]
系由 $p$-进收敛的几何级数求和，故 $z$ 为有理数。

**(b)** 截断式排印有讹，取 $s_n=\sum_{k\le k_n}c_kp^k$，则 $v_p(z-s_n)=k_{n+1}$。若 $z$ 代数，取最小多项式清分母为 $P\in\mathbb Z[X]$，设 $d=\deg P$。特征零下 $P'(z)\ne0$，故
\[
\frac{P(s_n)}{s_n-z}\longrightarrow P'(z)
\]
在 $\mathbb Q_p$ 成立，因而充分大的 $n$ 有 $v_p(P(s_n))=k_{n+1}+v_p(P'(z))$ 且 $P(s_n)\ne0$。另一方面 $s_n$ 是小于 $p^{k_n+1}$ 的非负整数，故
\[
p^{k_{n+1}+v_p(P'(z))}\le |P(s_n)|\le C p^{d(k_n+1)}
\]
（左式用非零整数能被其 $p$-因子整除）。这使 $k_{n+1}/k_n$ 最终有上界，矛盾。

---

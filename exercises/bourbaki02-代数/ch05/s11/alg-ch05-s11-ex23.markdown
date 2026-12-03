## 题面

设 $n$ 和 $p$ 是两个奇且互异的素数。

a) 设 $Q \in F_{p}[X]$ 为分圆多项式 $\Phi_{n}$ 的像。证明：Q 的不可约因子的个数 i 为偶数当且仅当 p 是模 n 的平方。（设 K 为 Q 的分裂域。证明 $\operatorname{Gal}(K/F_{p})$ 可等同于 $(\mathbf{F}_{n})^{*}$ 的由 p 的像生成的子群。研究指标 $((\mathbf{F}_{n})^{*}: \operatorname{Gal}(K/F_{p}))$ 的奇偶性。）

b) 证明 $\mathbf{X}^n - 1 \in \mathbf{F}_p[\mathbf{X}]$ 的判别式是

$$
(- 1) ^ {\frac {n (n - 1)}{2} + n - 1} n ^ {n}.
$$

c) 证明： $i$ 是偶数当且仅当 $(-1)^{\frac{n(n - 1)}{2}} n$ 是模 $p$ 的平方（把习题 22 应用于多项式 $\mathbf{X}^n - 1$ ）。

$$
\left(\frac {n}{p}\right) = 1
$$

$$
\left(\frac {n}{p}\right) = - 1
$$

$\left(\frac{n}{p}\right)\left(\frac{p}{n}\right) = (-1)^{\frac{(n - 1)(p - 1)}{4}}$ （“二次互反律”）。

## 解答

**a)** $\Phi_n$ 在 $\mathbf F_p$ 中的根为 $\zeta^a$（$a\in\mathbf F_n^\times$），其中 $\zeta$ 为一个本原 $n$ 次根。Frobenius 把 $a$ 乘以 $p$，故分裂域的群可视为 $\mathbf F_n^\times$ 的子群 $\langle p\rangle$。不可约因子的个数 $i$ 等于轨道数，即指数 $[\mathbf F_n^\times:\langle p\rangle]$。由于 $\mathbf F_n^\times$ 是偶数阶循环群，这一指数为偶数当且仅当 $p$ 属于平方子群。

**b)** 对 $f=X^n-1$，各根 $\alpha_j$ 互异，且 $\prod_j\alpha_j=(-1)^{n-1}$。于是
$$
\operatorname{disc}(f)
=(-1)^{n(n-1)/2}\prod_jf'(\alpha_j)
=(-1)^{n(n-1)/2+(n-1)^2}n^n
=(-1)^{n(n-1)/2+n-1}n^n.
$$

**c)** $f=(X-1)Q$ 有 $i+1$ 个不可约因子，其分裂域群循环。由于 $n$ 为奇数，习题 22 表明 $i$ 为偶数当且仅当判别式是平方。由 b)，其平方类是 $(-1)^{(n-1)/2}n$。结合 a)，并用 $(-1/p)=(-1)^{(p-1)/2}$，得到
$$
\left(\frac p n\right)
=\left(\frac{(-1)^{(n-1)/2}n}{p}\right)
=(-1)^{(n-1)(p-1)/4}\left(\frac n p\right).
$$
所以 $(n/p)$ 为 $+1$ 当且仅当 $(p/n)=(-1)^{(n-1)(p-1)/4}$，否则为 $-1$，即二次互反律。

---

## 题面

一个有理分式 $f \in K(X_1, X_2, \ldots, X_n)$ 被称为齐次的，如果它等于两个齐次多项式之商（分母 $\neq 0$ ). 证明：为使 $f$ 是齐次的，必要且充分条件是

$$
f \left(\mathrm{ZX} _ {1}, \mathrm{ZX} _ {2}, \dots , \mathrm{ZX} _ {n}\right) = \mathrm{Z} ^ {d} f \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}\right)
$$

其中 $d$ 是 $f$ 的次数。

## 解答

设 $f=P/Q\ne0$。若 $P,Q$ 分别齐次且次数为 $p,q$，则 $P(Z\mathbf X)=Z^pP(\mathbf X)$、$Q(Z\mathbf X)=Z^qQ(\mathbf X)$，相除即得题中等式，且 $d=p-q$。

反之，令 $P_p$、$Q_q$ 分别为 $P,Q$ 的最高次齐次部分，所以 $d=p-q$。题中等式可写为 Laurent 多项式恒等式
$$
P(Z\mathbf X)Q(\mathbf X)=Z^{p-q}P(\mathbf X)Q(Z\mathbf X).
$$
比较 $Z^p$ 的系数，得 $P_pQ=PQ_q$，故 $f=P_p/Q_q$ 是齐次有理分式。零分式本身为齐次式，缩放等式对每个整数指数都成立。

---

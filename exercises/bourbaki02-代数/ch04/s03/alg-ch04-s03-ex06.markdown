## 题面

将欧拉恒等式推广到特征 0 的域上的齐次有理分式（习题3）（考虑有理分式 $\frac{1}{Z^m} f(ZX_1, ZX_2, ..., ZX_n)$ 关于 $Z$ ，并利用习题5）。

## 解答

对非零有理分式 $f$ 和整数 $m$，令 $H(Z)=Z^{-m}f(ZX_1,\ldots,ZX_n)$，将它视为 $K(\mathbf X)(Z)$ 中的有理分式。由链式法则和商法则，
$$
\frac{dH}{dZ}
=Z^{-m-1}\left(\sum_i (ZX_i)(\partial_i f)(Z\mathbf X)-mf(Z\mathbf X)\right).
$$
若 $f$ 齐次且次数为 $m$，则第 3 题给出 $H(Z)=f(\mathbf X)$。令上式在 $Z=1$ 处取值，便得欧拉恒等式
$$
\sum_{i=1}^n X_i\,\partial_i f=mf .
$$

反之，若此恒等式成立，则上式为零。因系数域 $K(\mathbf X)$ 的特征为 $0$，第 5 题说明 $H$ 与 $Z$ 无关，故等于 $H(1)=f(\mathbf X)$。第 3 题的齐次判据于是适用。具体地，若 $f=P/Q$，交叉相乘并比较 $Z$ 次数先得 $m=\deg P-\deg Q$。零分式当然满足恒等式。

---

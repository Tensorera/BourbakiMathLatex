## 题面

\* 由习题 8 推出，积分

$$
\int_ {0} ^ {\infty} d x \int_ {0} ^ {\infty} e ^ {- y x ^ {2}} \sin y d y \quad \text { and } \quad \int_ {0} ^ {\infty} d y \int_ {0} ^ {\infty} e ^ {- y x ^ {2}} \sin y d x
$$

存在且相等。*

## 解答

令 \(I=J=]0,\infty[\)。\(y\) 在远离零的紧区间取值时，\(x\) 积分由 \(e^{-c x^2}\) 控制；\(x\) 在远离零的紧区间取值时，\(y\) 积分由 \(e^{-c^2 y}\) 控制。这验证习题 8 的前两条。

令 \(A_H(y)=\int_H e^{-yx^2}\,dx\)。它非负递减，且 \(A_H(y)\le\sqrt\pi/(2\sqrt y)\)，与 \(H\) 无关。近 \(0\) 时 \(A_H(y)|\sin y|\le C\sqrt y\)。在无穷端，\(\sin y\) 在任一有限区间的积分绝对值不超过 \(2\)，用第二中值定理可知 \(|\int_R^S A_H(y)\sin y\,dy|\le2A_H(R)\le C/\sqrt R\)。故外层 \(y\) 积分对 \(H\) 一致收敛。第三条成立，所给积分存在且相等。

---

## 题面

设 A 为 C 上的幺代数，带有一个分离的局部凸拓扑，使得 A 中的乘法分别连续。

。称元素 $a \in A$ 为正则的，如果存在 $r \geqslant 0$，使得 $a - \lambda$ 对 $|\lambda| \geqslant r$ 可逆，且使得 $(a - \lambda)^{-1}$（对 $|\lambda| \geqslant r$）所成的集合有界。

**a)** 若 a 正则，则 $\lambda(a-\lambda)^{-1}$ 对 $|\lambda|\geqslant r$ 有界。

**b)** 若映射 $x \mapsto x^{-1}$ 在 1 的一个邻域中有定义且在点 1 处连续，则 A 的每个元素都是正则的。

**c)** 对每个 $a \in A$，设 $U_{a}$ 为使 $\lambda \in C$，且 $(a - \mu)^{-1}$（对 $\mu$ 取遍 $\lambda$ 的一个邻域）存在且有界的元素所成的集合。设 $S_{a} = C - U_{a}$。则 $S_{a}$ 是闭的；且若 a 正则，则 $S_{a}$ 是紧的且非空（假定 $A \neq \{0\}$）。

**d)** 设 $a \in A$。函数 $\lambda \mapsto (a - \lambda)^{-1}$ 在 $U_{a}$ 中全纯。

**e)** 设 $a \in A$。为使 $\lambda \in U_{a}$，充要条件是 $a - \lambda$ 有正则逆。

**f)** 若 A 的每个元素都正则，且 A 是域，则 $A = C \cdot 1$。

## 解答

a) 由 $(a-\lambda)^{-1}a-\lambda(a-\lambda)^{-1}=1$，有界预解族经固定乘法仍有界，故 $\lambda(a-\lambda)^{-1}$ 有界。

b) 当 $|\lambda|$ 大时，$1-a/\lambda$ 落入给定单位邻域，且其逆趋于 1。$ (a-\lambda)^{-1}=-\lambda^{-1}(1-a/\lambda)^{-1}$，所以满足正则性。

c)、d) $U_a$ 按定义开。令 $F(\lambda)=(a-\lambda)^{-1}$。在 $U_a$ 内，
$$
F(\mu)-F(\lambda)=(\mu-\lambda)F(\mu)F(\lambda).
$$
局部有界性与右乘固定元素连续，先给连续性，再除以 $\mu-\lambda$ 给复导数 $F(\lambda)^2$，故全纯。正则性使 $S_a$ 紧。若其为空，任取连续线性泛函 $\ell$，$\ell(F(\lambda))$ 是整函数，且由 a) 在无穷远趋零，故恒零。局部凸分离性使 $F=0$，与 $1\ne0$ 矛盾。

e) 必须先有 $b=(a-\lambda)^{-1}$。对非零大 $\mu$，$b-\mu$ 可逆恰当 $a-\lambda-\mu^{-1}$ 可逆，因为 $b-\mu=-\mu(a-\lambda-\mu^{-1})b$。若 $\lambda\in U_a$，则 $\mu(b-\mu)^{-1}=-b^{-1}F(\lambda+\mu^{-1})$ 有界，故 $b$ 正则。反向 $b$ 正则推出左侧有界（用 a)），再固定乘以 $b$，得附近的 $F$ 有界；添上 $\lambda$ 即属 $U_a$。

f) 若 $a$ 非标量，在除代数中每个 $a-\lambda$ 的逆存在，且按假设正则，故 e) 给 $U_a=\mathbb C$。这与 c) 矛盾，故所有元素为标量。

---

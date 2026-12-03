## 题面

¶ 我们假设第 3 小节的诸条件成立。

a) 对 E 的每个自同态 u，设 $(e_{i})$ 是由 $u^{*}u$ 的特征向量组成的一个 E 的标准正交基，$\rho_{i}$ 是 $u^{*}u$ 对应于向量 $e_{i}$ 的特征值；我们置 $s(u) = (\sum_{i=1}^{n} \rho_{i})^{1/2}$（当 A 交换时，这是 $\mathrm{Tr}(u^{*}u)$ 的平方根）；我们有 $s(u^{*}) = s(u)$。若 u、v 是 E 的两个自同态，U、V 是它们关于 E 的同一标准正交基的矩阵，证明对元素在 K 中的矩阵 $UV^{*} + VU^{*}$，有 $(\mathrm{Tr}(UV^{*} + VU^{*}))^{2} \leqslant 4s(u)s(v)$（注意 $(u^{*} + \lambda v^{*})(u + \lambda v)$ 对每个 $\lambda \in K$ 是正埃尔米特的）；由此推出 $s(u + v) \leqslant s(u) + s(v)$。若此外 A 是交换的，则有

$$
\left| \operatorname{Tr} (u v) \right| ^ {2} \leqslant s (u) s (v) \quad \text { and } \quad \left| \operatorname{Tr} (u) \right| \leqslant \sqrt {n} s (u)
$$

（利用习题 14 b) 把 $u$ 写成一个乘积）。

b) 我们进一步假设 A 是交换的（故等于 K 或 K(i)）。若 $H_{1}, H_{2}$ 是两个正埃尔米特方阵，证明有 $\mathrm{Tr}(H_{1}H_{2}) \geqslant 0$（化归到 $H_{2}$ 是对角矩阵的情形）。由此推出我们有（用习题 17 的记号）

$$
\left| \operatorname{Tr} (H _ {1} H _ {2}) \right| \leqslant \varphi (H _ {1}) \operatorname{Tr} (H _ {2}) \leqslant \operatorname{Tr} (H _ {1}) \operatorname{Tr} (H _ {2}).
$$

从这些不等式推出：对 E 的任意两个自同态 $u, \nu$，我们有 $s(u\nu) \leqslant s(u)s(\nu)$。

c) 仍假设 A 是交换的，设 $\prod_{i=1}^{n}(x-\lambda_i)$ 是 E 的任一自同态 $u$ 的特征多项式的分解为线性因式之积；证明有 $\sum_{i=1}^{n}|\lambda_i|^2\leqslant(s(u))^2$，且要使不等式两边相等，必须且只需 $u$ 是正规的（利用习题 12）。

## 解答

**a)** 在标准正交基下，$s(u)^2=\sum_{ij}|U_{ij}|^2$。可将 $U$ 作奇异值分解来核对此式，因为酉矩阵左右作用分别保持列、行总平方和，而对角奇异值平方和即为定义中的和。由此 $s(u^*)=s(u)$。矩阵 $UV^*+VU^*$ 的对角元在 $K$，所以其迹是 $2\operatorname{Re}\sum_{ij}U_{ij}\overline{V_{ij}}$，无须要求其全部条目在 $K$。对矩阵的实分量用 Cauchy–Schwarz，得
$$
(\operatorname{Tr}(UV^*+VU^*))^2\le4s(u)^2s(v)^2.
$$
展开 $s(u+v)^2$ 即得所求三角不等式。交换时同样对条目用 Cauchy–Schwarz 得
$$
|\operatorname{Tr}(uv)|^2\le s(u)^2s(v)^2,\qquad
|\operatorname{Tr}(u)|\le\sqrt n\,s(u).
$$
前两处平方型不等式的右端必须如上带平方。题面写成 $4s(u)s(v)$ 与 $s(u)s(v)$ 时，即一维 $u=v=2$ 已分别给出 $64>16$ 与 $16>4$ 的反例。

**b)** 对 $H_2$ 作酉对角化后，由迹的循环不变性，设 $H_2=\operatorname{diag}(d_i)$，$d_i\ge0$。于是 $\operatorname{Tr}(H_1H_2)=\sum_i (H_1)_{ii}d_i\ge0$。$H_1$ 的每个对角值不超过最大特征值，可用标准正交特征基展开该单位坐标向量验证。因此
$$
\operatorname{Tr}(H_1H_2)\le\varphi(H_1)\operatorname{Tr}(H_2)
\le\operatorname{Tr}(H_1)\operatorname{Tr}(H_2).
$$
把 $H_1,H_2$ 取为 $u^*u,vv^*$，再用迹循环性，得 $s(uv)^2\le s(u)^2s(v)^2$，开非负平方根即可。

**c)** 复数情形用习题 12 作酉上三角化，实情形先复化。$s(u)^2$ 为三角矩阵条目的平方和，其中对角元依重数为 $\lambda_i$，所以得不等式。等号当且仅当所有非对角元为零，这使 $u$ 酉对角化而正规。反过来正规时谱定理给出这样的对角化，故等号成立。实情形在复化上正规也等价于原矩阵正规。

---

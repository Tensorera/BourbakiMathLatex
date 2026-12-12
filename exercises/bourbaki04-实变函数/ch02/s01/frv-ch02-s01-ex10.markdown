## 题面

设 $\mathbf{f}$ 是 $[a, b]$ 上的规则函数，取值于 E 中；设 $\mathbf{g}$ 是 $[a, c]$（$c > b$）上的规则函数，取值于 F 中；并设 $(\mathbf{x}, \mathbf{y}) \mapsto [\mathbf{x}, \mathbf{y}]$ 是 $\mathrm{E} \times \mathrm{F}$ 到 G 中的连续双线性映射（E, F, G 是完备赋范空间）。证明

$$
\lim _ {h \rightarrow 0, h > 0} \int_ {a} ^ {b} [ \mathbf {f} (t). \mathbf {g} (t + h) ] d t = \int_ {a} ^ {b} [ \mathbf {f} (t). \mathbf {g} (t) ] d t
$$

（化为 $\mathbf{f}$ 是阶梯函数的情形）。

## 解答

设 \(\|[x,y]\|\le C\|x\|\|y\|\)。在 \(0\le h\le c-b\) 上，以阶梯函数 \(s\) 一致逼近 \(f\) 时，积分的误差一致不超过 \(C(b-a)\|g\|_\infty\|f-s\|_\infty\)，故只须证阶梯函数情形。有限个分点不影响积分。对于 \(s\) 在 \((u,v)\) 上的常值 \(x\)，其对应积分为
\[
[x,\int_{u+h}^{v+h}g(t)\,dt].
\]
与 \(h=0\) 时的差至多为 \(2C\|x\|\|g\|_\infty h\)（分拆为两端的平移差）。对有限段求和，再令一致逼近误差趋零。

---

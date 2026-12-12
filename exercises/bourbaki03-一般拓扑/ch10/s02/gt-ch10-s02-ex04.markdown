## 题面

设 X、Y、Z 是三个一致空间。

a) 设 H 是 $\mathcal{C}(\mathrm{Y};\mathrm{Z})$ 的一个一致等度连续子集。若 H、$\mathcal{C}(\mathrm{X};\mathrm{Y})$ 与 $\mathcal{C}(\mathrm{X};\mathrm{Z})$ 都赋有一致收敛的一致结构，证明映射 $(u,v)\to u\circ v$ (从 $\mathrm{H}\times \mathcal{C}(\mathrm{X};\mathrm{Y})$ 到 $\mathcal{C}(\mathrm{X};\mathrm{Z})$ 中)是一致连续的。

b) 设 K 是 $\mathcal{C}(\mathbf{X};\mathbf{Y})$ 的一个一致等度连续子集，L 是 $\mathcal{C}(\mathbf{Y};\mathbf{Z})$ 的一个一致等度连续子集。证明当 u 跑遍 K 而 v 跑遍 L 时映射 $v \circ u$ 所成之集是 $\mathcal{C}(\mathbf{X};\mathbf{Z})$ 的一个一致等度连续子集。

## 解答

**(a)** 给定 \(Z\) 的伴随 \(V\)，取对称 \(W\) 使 \(W^2\subset V\)，再由 \(H\) 一致等度连续取 \(Y\) 的伴随 \(D\)，使得 \((y,y')\in D\) 时总有 \((u(y),u(y'))\in W\)。若 \(u,u'\) 在 \(Y\) 上处处为 \(W\)-近，且 \(v,v'\) 在 \(X\) 上处处为 \(D\)-近，则对每个 \(x\)，
\[
 u(v(x)),\quad u(v'(x)),\quad u'(v'(x))
\]
是两段 \(W\)-近，故首尾处处 \(V\)-近。这是复合映射的一致连续性。

**(b)** 先由 \(L\) 的一致等度连续性取 \(Y\) 中的一个共同伴随 \(D\) 对应指定的 \(Z\) 伴随，再由 \(K\) 取 \(X\) 的一个共同伴随，把其各对像送入 \(D\)。于是任何 \(v\circ u\) 都把最后得到的伴随送入指定的 \(Z\) 伴随。

---

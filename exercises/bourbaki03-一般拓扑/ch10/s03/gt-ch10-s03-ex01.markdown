## 题面

设 X 是拓扑空间，Y 是度量空间。证明在 X 的每个点处的振幅（第 IX 章，§ 2，第 3 号）都 $\leqslant\alpha$ 的 X 到 Y 中的映射全体所成之集（其中 $\alpha$ 是一个给定的实数 >0）在空间 $\mathcal{F}_{u}(\mathbf{X};\mathbf{Y})$ 中是闭的。

## 解答

设 \(\operatorname{osc}_x(u)=\inf_{U\ni x}\operatorname{diam}u(U)\)，其中 \(U\) 遍历邻域。若 \(u,v\) 的一致距离小于 \(\eta\)，则对每个 \(U\) 有 \(\operatorname{diam}u(U)\le\operatorname{diam}v(U)+2\eta\)，所以 \(\operatorname{osc}_x(u)\le\operatorname{osc}_x(v)+2\eta\)。若 \(u\) 在题述集合的闭包中，对每个 \(\eta>0\) 取此集合中一个 \(v\) 与它一致距离小于 \(\eta\)，便得各点振幅不超过 \(\alpha+2\eta\)。令 \(\eta\to0\) 即得闭性。

---

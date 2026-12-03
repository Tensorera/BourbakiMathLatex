## 题面

设 X 是道路连通拓扑空间，设 $f: X \to X$ 是同胚。设 T 是 $X \times I$ 的商空间，商所取的是使点 $(x,0)$ 与 $(f(x),1)$ 对每个 $x \in X$ 均等价的最细等价关系。记 $p: X \times I \to T$ 为典范映射；记 $j\colon X\to T$ 为由 $x\mapsto p(x,1/2)$ 给出的映射。设 a 是 X 中的一点，设 $c\in\Lambda_{f(a),a}(X)$ 是起点为 $f(a)$、终点为 $a$ 的道路，并记 $\gamma=[c]$。

**a)** 证明从 I 到 T 的映射由 $t \mapsto p(a, \frac{1}{2} - t)$（当 $t \in [0, \frac{1}{2}]$）以及 $t \mapsto p(c(2t - 1), \frac{3}{2} - t)$（当 $t \in ]\frac{1}{2}, 1]$）给出，是 T 中基于 $j(a)$ 的圈。记其类为 $\delta$。

**b)** 设 S 是从 $\pi_{1}(\mathrm{X},a)*\mathbf{Z}$ 到 $\pi_{1}(\mathrm{T},j(a))$ 的唯一群同态，它将类 $v\in\pi_{1}(\mathrm{X},a)$ 映为 $j_{*}(v)$，并将 Z 中的元素 t=1 映为类 $\delta$。证明同态 S 是满射，且其核是包含元素 $vt(\gamma^{-1}f_{*}(v)\gamma)^{-1}t^{-1}$（$v\in\pi_{1}(\mathrm{X},a)$）的最小正规子群。

**c)** 对 $v \in \pi_{1}(X, a)$，置 $\varphi(v) = \gamma^{-1} f_{*}(v) \gamma$；证明 $\varphi$ 是群 $\pi_{1}(X, a)$ 的自同构。设 $\varphi: \mathbf{Z} \to \operatorname{Aut}(\pi_{1}(X, a))$ 是将 1 映为 $\varphi$ 的唯一群同态。构造从群 $\pi_{1}(T, j(a))$ 到 Z 与 $\pi_{1}(X, a)$ 的外半直积（对应作用为 $\varphi$）的同构。

## 解答

---

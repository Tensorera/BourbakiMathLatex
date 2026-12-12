## 题面

设 X 是道路连通拓扑空间，设 $f: X \to X$ 是同胚。设 T 是 $X \times I$ 的商空间，商所取的是使点 $(x,0)$ 与 $(f(x),1)$ 对每个 $x \in X$ 均等价的最细等价关系。记 $p: X \times I \to T$ 为典范映射；记 $j\colon X\to T$ 为由 $x\mapsto p(x,1/2)$ 给出的映射。设 a 是 X 中的一点，设 $c\in\Lambda_{f(a),a}(X)$ 是起点为 $f(a)$、终点为 $a$ 的道路，并记 $\gamma=[c]$。

**a)** 证明从 I 到 T 的映射由 $t \mapsto p(a, \frac{1}{2} - t)$（当 $t \in [0, \frac{1}{2}]$）以及 $t \mapsto p(c(2t - 1), \frac{3}{2} - t)$（当 $t \in ]\frac{1}{2}, 1]$）给出，是 T 中基于 $j(a)$ 的圈。记其类为 $\delta$。

**b)** 设 S 是从 $\pi_{1}(\mathrm{X},a)*\mathbf{Z}$ 到 $\pi_{1}(\mathrm{T},j(a))$ 的唯一群同态，它将类 $v\in\pi_{1}(\mathrm{X},a)$ 映为 $j_{*}(v)$，并将 Z 中的元素 t=1 映为类 $\delta$。证明同态 S 是满射，且其核是包含元素 $vt(\gamma^{-1}f_{*}(v)\gamma)^{-1}t^{-1}$（$v\in\pi_{1}(\mathrm{X},a)$）的最小正规子群。

**c)** 对 $v \in \pi_{1}(X, a)$，置 $\varphi(v) = \gamma^{-1} f_{*}(v) \gamma$；证明 $\varphi$ 是群 $\pi_{1}(X, a)$ 的自同构。设 $\varphi: \mathbf{Z} \to \operatorname{Aut}(\pi_{1}(X, a))$ 是将 1 映为 $\varphi$ 的唯一群同态。构造从群 $\pi_{1}(T, j(a))$ 到 Z 与 $\pi_{1}(X, a)$ 的外半直积（对应作用为 $\varphi$）的同构。

## 解答

**a)** 在两段交点，第一段的值是 $p(a,0)$，第二段的起值是 $p(f(a),1)$，由等价关系相同。两端值都是 $p(a,1/2)$，故粘合得到所述圈。

**b)** 在 $X\times\mathbb R$ 上令 $D(x,s)=(f(x),s+1)$。对 $\langle D\rangle$ 取商即 $T$：用每个长度小于 1 的时间区间作局部图，或用各基本带 $[k,k+1]$ 的端部识别来验证商拓扑。投影是覆盖，因这些时间区间的不同整数平移不交。在 $(a,1/2)$ 处把 $\delta$ 提升，前一段横坐标恒为 $a$，后一段横坐标为 $f^{-1}(c(2t-1))$，两段时间坐标均向下，终点为 $D^{-1}(a,1/2)$。

按先走左因子的拼接约定，用提升的终点所对应的 $D^{-n}$ 定义整数绕数。它是满同态 $\pi_1(T,j(a))\to\mathbb Z$，$\delta$ 映到 1。其核是覆盖空间中闭圈的像，故等于 $j_*\pi_1(X,a)$（用 $X\times\mathbb R$ 的自然形变收缩），且 $j_*$ 单射。由此 $S$ 满射。

令 $\varphi(v)=\gamma^{-1}f_*(v)\gamma$。提升 $\delta\,j_*(\varphi(v))\,\delta^{-1}$ 并投影到 $X$，所得路径类
\[
[f^{-1}c]\,\bigl([f^{-1}c]^{-1}v[f^{-1}c]\bigr)\,[f^{-1}c]^{-1}=v.
\]
故 $j_*(v)\delta=\delta j_*(\varphi(v))$，即题给关系元在核中。另一方面，商去这些关系后，可把任一字重排为 $v t^n$，因为 $v t=t\varphi(v)$ 且 $\varphi$ 是同构。若其在 $T$ 中为单位元，绕数给 $n=0$，而 $j_*$ 单射给 $v=1$，所以没有其他关系。这就确定了核。

**c)** $f_*$ 是换到基点 $f(a)$ 的同构，而以 $\gamma$ 换基点回 $a$ 也是同构，故 $\varphi\in\operatorname{Aut}(\pi_1(X,a))$。在按通常公式
\[
(v,m)(w,n)=(v\varphi^m(w),m+n)
\]
定义的外半直积 $\pi_1(X,a)\rtimes_\varphi\mathbb Z$ 中，映射 $(v,m)\mapsto j_*(v)\delta^{-m}$ 是同态，因为 $\delta^{-1}j_*(v)\delta=j_*(\varphi(v))$。由 **b)** 的正规式和整数绕数它双射，取其逆即给所求同构。这里 $\delta^{-1}$ 对应采用此乘法约定的整数 $1$。

---

## 题面

(a) 证明 $\tau_{12}\tau_{34},\tau_{13}\tau_{24},\tau_{14}\tau_{23}$ 这些交错群 $\mathfrak{A}_4$ 的元素与单位元一起构成 $\mathfrak{A}_4$ 的一个交换子群 H。证明 H 在 $\mathfrak{A}_4$ 中和 $\mathfrak{S}_4$ 中都是正规的，并且 $\mathfrak{A}_4 / \mathrm{H}$ 是 3 阶循环群。

(b) 证明 H 在 $S_{4}$ 中的中心化子等于 H。由此推出，映射 $s \mapsto (h \mapsto shs^{-1})$ 把 $S_{4}$ 映入 $\operatorname{Aut}(H)$，并在过渡到商群时定义了 $S_{4}/H$ 到 $\operatorname{Aut}(H)$ 上的一个同构，且后一群同构于 $S_{3}$。

(c) 设 $\mathbf{K}$ 是 $\mathbf{H}$ 的一个 2 阶子群。证明 $\mathbf{K}$ 在 $\mathfrak{A}_4$ 中不正规。

## 解答

**(a)** 记 $u=(12)(34)$、$v=(13)(24)$、$w=(14)(23)$。三者都是偶置换，且平方为 $1$。直接计算得 $uv=w$，取逆给出 $vu=w$，从而 $H=\{1,u,v,w\}$ 是交换子群。任意共轭只重命名数字，因此置换这三个非单位元素。于是 $H$ 在 $\mathfrak S_4$ 和 $\mathfrak A_4$ 中均正规，$\mathfrak A_4/H$ 的阶为 $12/4=3$，故为循环群。

**(b)** $H$ 在四个对象上的作用是正则的。事实上，对任一点 $a$，$1,u,v,w$ 将其分别映到四个不同的点。若 $s$ 与 $H$ 交换，取 $h\in H$ 使 $s(a)=h(a)$。对任意 $b=k(a)$，其中 $k\in H$，有 $s(b)=k(s(a))=kh(a)=hk(a)=h(b)$。故 $s=h$，所以中心化子就是 $H$。共轭同态 $\mathfrak S_4\to\operatorname{Aut}(H)$ 的核为这个中心化子。$H$ 的任意非单位元素置换都保持乘法，因为任意两个不同的非单位元素之积是第三个。由此 $\operatorname{Aut}(H)\simeq\mathfrak S_3$，其阶为 $6$，等于 $[\mathfrak S_4:H]$，所以诱导的单射 $\mathfrak S_4/H\to\operatorname{Aut}(H)$ 是满射。

**(c)** 每个二阶子群由 $u,v,w$ 中一个元素生成。用 $(123)\in\mathfrak A_4$ 共轭会轮换 $u,v,w$，将该子群送到不同的二阶子群。因此没有这样的子群在 $\mathfrak A_4$ 中正规。

---

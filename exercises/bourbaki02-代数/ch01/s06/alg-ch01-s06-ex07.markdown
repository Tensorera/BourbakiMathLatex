## 题面

设 G 和 A 是两个群，其中 A 是交换的。设 $\tau$ 是 G 到 A 的自同构群 $\operatorname{Aut}(\mathbf{A})$ 的一个同态；若 $g \in \mathbf{G}$、$a \in \mathbf{A}$，我们记 $^g a = \tau(g)(a)$。G 到 A 的交叉同态是指满足如下条件的任意映射 $\phi: \mathbf{G} \to \mathbf{A}$：

$$
\phi (g g ^ {\prime}) = \phi (g) + ^ {g} \phi (g ^ {\prime}),
$$

其中群 A 以加法记法书写。G 到 A 的交叉同态在加法下构成一个群，记为 Z(G, A)。

(a) 若 $a \in \mathbf{A}$，映射 $g \mapsto {}^g a - a$ 记为 $\theta_a$。证明 $a \mapsto \theta_a$ 是一个同态 $\theta$，它把 $\mathbf{A}$ 映入 $Z(\mathbf{G}, \mathbf{A})$。$\theta$ 的核是 $\mathbf{A}$ 的由在 $G$ 作用下不变的元素组成的子群。$\theta$ 的像记为 $B(\mathbf{G}, A)$。

(b) 设 $\mathbf{X} = \mathbf{A} \times_{\tau} \mathbf{G}$ 为 $\mathbf{G}$ 与 $\mathbf{A}$ 的半直积。若 $\phi$ 是 $\mathbf{G}$ 到 $\mathbf{A}$ 的一个映射，证明 $g \mapsto (\phi(g), g)$ 是 $\mathbf{X}$ 的一个截面，当且仅当 $\phi$ 属于 $\mathbf{Z}(\mathbf{G}, \mathbf{A})$。为使对应于 $\phi_1, \phi_2 \in \mathbf{Z}(\mathbf{G}, \mathbf{A})$ 的截面相互之间被 $\mathbf{A}$ 的一个元素共轭，必要且充分的条件是 $\phi_1 \equiv \phi_2 \bmod. \mathbf{B}(\mathbf{G}, \mathbf{A})$。

(c) 设 $\mathbf{F} \xrightarrow{i} \mathbf{E} \xrightarrow{p} \mathbf{G}$ 是 $\mathbf{G}$ 的一个扩张，其核为群 $\mathbf{F}$，后者的中心等于 $\mathbf{A}$。假设：若 $y \in \mathbf{E}$ 且 $x = p(y)$，则

$$
i (x f) = y. i (f). y ^ {- 1}
$$

对所有 $f \in \mathbf{A}$ 成立。若 $\phi \in \mathbf{Z}(\mathbf{G}, \mathbf{A})$，设 $u_{\phi}$ 为 $\mathbf{E}$ 到 $\mathbf{E}$ 的由公式 $u_{\phi}(y) = i(\phi(p(y))) .y$ 给出的映射。证明 $\phi \mapsto u_{\phi}$ 是 $\mathbf{Z}(\mathbf{G}, \mathbf{A})$ 到 $\operatorname{Aut}(\mathbf{E})$（扩张 $\mathbf{E}$ 的自同构群）上的一个同构。这个同构把 $\mathbf{B}(\mathbf{G}, \mathbf{A})$ 映到由自同构 $\operatorname{Int}_{\mathbf{E}}(x)$（其中 $x$ 遍历 $\mathbf{A}$）所成的群。

## 解答

**(a)** 对每个 $a\in A$，

$$
\theta_a(gg')={}^g({}^{g'}a-a)+({}^ga-a)
=\theta_a(g)+{}^g\theta_a(g').
$$

所以 $\theta_a\in Z(G,A)$。$G$ 的每个元作用为加法自同构，故 $\theta_{a+b}=\theta_a+\theta_b$，而 $\theta_a=0$ 正好表示所有 $g$ 都固定 $a$。

**(b)** 使用乘法 $(a,g)(b,h)=(a+{}^gb,gh)$，$s_\phi(g)=(\phi(g),g)$ 自动是投影的右逆，且保持乘法当且仅当 $\phi(gh)=\phi(g)+{}^g\phi(h)$。再计算由 $(a,1)$ 作共轭，

$$
(a,1)s_\phi(g)(-a,1)=(\phi(g)-\theta_a(g),g).
$$

故两个截面经 $A$ 中元素共轭恰在对应交叉同态相差一个 $\theta_a$ 时发生。

**(c)** 对 $\phi\in Z(G,A)$，由共轭作用的假设和交叉同态条件，

$$
\begin{aligned}
u_\phi(y)u_\phi(z)
&=i\!\left(\phi(p(y))+{}^{p(y)}\phi(p(z))\right)yz\\
&=u_\phi(yz).
\end{aligned}
$$

$\phi(1)=0$，故 $u_\phi$ 在 $i(F)$ 上是恒等，并满足 $p u_\phi=p$。这些映射满足 $u_\phi u_\psi=u_{\phi+\psi}$，特别地 $u_{-\phi}$ 是逆。由 $p$ 满射、$i$ 单射，$\phi\mapsto u_\phi$ 单射。

反过来，设 $u$ 是扩张的自同构，即逐点固定 $i(F)$ 且 $pu=p$。令 $\delta(y)=u(y)y^{-1}\in i(F)$。对 $f\in F$，$yi(f)y^{-1}$ 在 $i(F)$ 中，所以被 $u$ 固定。这给出 $u(y)i(f)u(y)^{-1}=yi(f)y^{-1}$。因 $yi(F)y^{-1}=i(F)$，得到 $\delta(y)$ 逐点中心化 $i(F)$，即 $\delta(y)\in i(A)$。又 $\delta(yi(f))=\delta(y)$，故存在唯一映射 $\phi:G\to A$ 使 $\delta(y)=i(\phi(p(y)))$。$u$ 保持乘法，就如上式比较所示，这恰给出 $\phi\in Z(G,A)$。所以所求同构成立。最后，$i(a)yi(a)^{-1}=i(a-{}^{p(y)}a)y$，即 $\operatorname{Int}_E(i(a))=u_{-\theta_a}$。因此 $B(G,A)$ 恰对应这些内自同构。

---

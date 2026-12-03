## 题面

都是同构。设 G 是一个群，且 H 是 G 的一个有限指数子群。我们令 $n = (G:H)$ .

a) 设 Q, M 为两个 $\mathbf{Z}^{(G)}$ -模。证明存在一个 $\mathbf{Z}$ -同态

$$
t: \operatorname{Hom} _ {\mathbf {Z} ^ {(H)}} (Q, M) \rightarrow \operatorname{Hom} _ {\mathbf {Z} ^ {(G)}} (Q, M)
$$

使得，对于 G 模 H 的类的每一组代表元系 $g_{1}, \ldots, g_{n}$ ，

$$
(t u) (q) = \sum_ {i = 1} ^ {n} g _ {i} u \left(g _ {i} ^ {- 1} q\right) \quad \text { for } \quad q \in \mathrm{Q}, \quad u \in \operatorname{Hom} _ {\mathbf {Z} (\mathrm{H})} (\mathrm{Q}, \mathrm{M}).
$$

若 $j: \operatorname{Hom}_{\mathbf{Z}(\mathbf{G})}(\mathbf{Q}, \mathbf{M}) \to \operatorname{Hom}_{\mathbf{Z}(\mathbf{H})}(\mathbf{Q}, \mathbf{M})$ 是典范嵌入，我们有 $t \circ j = n$ 倍恒等映射。

b) 设 N 为一个右 $\mathbf{Z}^{(G)}$ -模。使用以下记号 $a$ )，证明存在一个 $\mathbf{Z}$ -同态定义 $\theta: \mathrm{N} \otimes_{\mathbf{Z}^{(G)}} \mathrm{Q} \to \mathrm{N} \otimes_{\mathbf{Z}^{(H)}} \mathrm{Q}$ 使得

$$
\theta (n \otimes q) = \sum_ {i = 1} ^ {n} n g _ {i} ^ {- 1} \otimes g _ {i} q \quad \text { for } \quad n \in \mathbf {N}, \quad q \in \mathbf {Q}.
$$

若 $p: \mathbf{N} \otimes_{\mathbf{Z}(\mathbf{H})} \mathbf{Q} \to \mathbf{N} \otimes_{\mathbf{Z}(\mathbf{G})} \mathbf{Q}$ 是典范映射，我们有 $p \circ \theta = n$ 倍恒等映射。

c) 设 P 是 $\mathbf{Z}^{(G)}$ -模 $\mathbf{Z}$ 的一个投射分解， $q$ 为一个整数。通过应用 $a$ 和 $b)$ 且取 $\mathbf{Q} = \mathbf{P}_q$ ，定义同态 $t^q: \mathrm{H}^q(\mathrm{H}, \mathrm{M}) \to \mathrm{H}^q(\mathrm{G}, \mathrm{M})$ 和 $\theta_q: \mathrm{H}_q(\mathrm{G}, \mathrm{N}) \to \mathrm{H}_q(\mathrm{H}, \mathrm{N})$ 。如果 $i$ 表示 H 到 G 的典范嵌入，我们有 $t^q \circ i^q = n$ 倍恒等映射，以及 $i_q \circ \theta_q = n$ 倍恒等映射。

d) 我们考虑 $\mathbf{Z}^{(G)}$ -模 $\hat{\mathbf{M}} = \operatorname{Hom}_{\mathbf{Z}^{(H)}} (\mathbf{Z}^{(G)}, \mathbf{M})$ 和 $\check{\mathbf{N}} = \mathbf{N} \otimes_{\mathbf{Z}^{(H)}} \mathbf{Z}^{(G)}$ （练习13）。取 $\mathbf{Q} = \mathbf{Z}^{(G)}$ ，我们从同态 $t$ 和 $\theta$ （$a)$ 和 $b)$ 中的）得到同态 $t_\mathbf{M}: \hat{\mathbf{M}} \to \mathbf{M}$ 和 $\theta_\mathbf{N}: \mathbf{N} \to \check{\mathbf{N}}$ 。证明这些同态是 $\mathbf{Z}^{(G)}$ -线性的。证明复合同态

$$
\begin{array}{c} \mathrm{H} ^ {q} (\mathrm{H}, \mathrm{M}) \xrightarrow {\stackrel {{(\vec {l} _ {q}) ^ {- 1}}} {{\longrightarrow}}} \mathrm{H} ^ {q} (\mathrm{G}, \stackrel {{\hat {\mathrm{M}}}} {{\longrightarrow}}) \xrightarrow {\mathrm{H} ^ {q} (\mathrm{G} , t _ {\mathrm{M}})} \mathrm{H} ^ {q} (\mathrm{G}, \mathrm{M}) \\ (\text {resp.} \mathrm{H} _ {q} (\mathrm{G}, \mathrm{N}) \xrightarrow {\mathrm{H} _ {q} (\mathrm{G} , \theta_ {\mathrm{N}})} \mathrm{H} _ {q} (\mathrm{G}, \check {\mathrm{N}}) \xrightarrow {\stackrel {{(\vec {l} _ {q}) ^ {- 1}}} {{\longrightarrow}}} \mathrm{H} _ {q} (\mathrm{H}, \mathrm{N})) \text {is equal to } t ^ {q} (\text {resp.} \theta_ {q}). \end{array}
$$

e) 设 $(g_{1},\ldots ,g_{n})$ 是 G 关于 H 的商类的代表元系，并令 $x\in \mathrm{H}^0 (\mathrm{H},\mathrm{M})$ 。证明我们有 $t^0 (x) = \sum_{i = 1}^{n}g_{i}x$ 。描述 $t^1$

f) 如果将群 $\mathrm{H}_{1}(\mathrm{G},\mathbf{Z})$ 和 $\mathrm{H}_{1}(\mathrm{H},\mathbf{Z})$ 分别与 G/(G, G) 和 H/(H, H) 等同起来，则同态 $t_{1}$ 被等同于一个同态（“转移”）V : G/(G, G) → H/(H, H)。若 s : $H \backslash G$ → G 是典范映射的一个截面，证明 V 是由映射 $V_{s}$ ：G → H 通过取商得到的，其中

$$
\mathrm{V} _ {s} (g) = \prod_ {x \in \mathrm{H} \backslash \mathrm{G}} s (x) g (s (x g)) ^ {- 1} \quad \text { for } \quad g \in \mathrm{G}.
$$

## 解答

记 $A=\mathbb Z[G],B=\mathbb Z[H]$，令 $m=[G:H]$。下文的张量公式用右陪集 $H\backslash G$ 的代表；Hom 的公式用左陪集 $G/H$ 的代表，两组可由取逆对应。

**(a)** 若将左陪集代表 $a$ 换成 $ah$，则 $ah\,u(h^{-1}a^{-1}q)=a u(a^{-1}q)$。因此和式独立于代表。左乘 $g$ 置换左陪集，把式子应用于 $gq$ 遂给出 $t(u)(gq)=g\,t(u)(q)$。若 $u$ 已 $G$-线性，每个加数都等于 $u(q)$，故 $tj=m\,1$。

**(b)** 对右陪集代表 $s$，替换为 $hs$ 时，
$$
y s^{-1}h^{-1}\otimes hs q=y s^{-1}\otimes sq
$$
由在 $B$ 上的平衡性成立。若比较 $yg\otimes q$ 与 $y\otimes gq$，将第二式的代表 $s$ 换变量为 $sg$，它仍遍历右陪集，故二者具有同一像。得到所需 $\theta$；再投影到 $A$ 上张量时，每个加数都为 $y\otimes q$，故 $p\theta=m\,1$。

**(c)** 平凡 $A$-模的投射分解 $P$ 限制后仍是平凡 $B$-模的投射分解。前两问的映射在 $Q$ 中自然，取 $Q=P_i$ 后与微分相容。$j,p$ 在同调上正是 $i^q,i_q$，故逐项恒等式给出 $t^q i^q=m\,1$ 与 $i_q\theta_q=m\,1$。

**(d)** 取 $Q=A$ 并用求值于 $1$，有 $t_M(F)=\sum_a aF(a^{-1})$ 与 $\theta_N(y)=\sum_s ys^{-1}\otimes s$。前两问关于 $Q$ 的自然性，对 $A$ 的各右乘映射应用，说明它们是所需的左、右 $A$-线性映射。更具体地，Shapiro 伴随将 $u:P_i\to M$ 送到 $q\mapsto(b\mapsto u(bq))$（$b\in A$）；再应用 $t_M$ 逐项得到 $t(u)(q)$。对链，在张量结合律下把 $\theta_N(y)\otimes q$ 送到 $\sum_s ys^{-1}\otimes sq$。故两复合确是 (c) 的映射。

**(e)** 取 $Q=\mathbb Z$，得到 $t^0(x)=\sum_a ax$。若 $\phi:H\to M$ 为交叉同态，设 $a_x$ 是左陪集 $x$ 的代表，置 $h(g,x)=a_{gx}^{-1}g a_x\in H$。则 $t^1[\phi]$ 由交叉同态
$$
g\longmapsto \sum_{x\in G/H}a_{gx}\,\phi(h(g,x))
$$
表示。为从 (a) 看出该公式，取右陪集的截面 $s$ 与左代表取逆对应，定义 $r(y)=y s(Hy)^{-1}$。这是左 $H$-等变的顶点映射 $G\to H$，把 $\phi$ 的齐次一上链拉回到限制后的 $G$ 标准分解。将其代入 (a) 在 $(1,g)$ 上的公式，重新编号即为上式。

**(f)** 对平凡系数，齐次边 $(1,g)$ 表示 $[g]$。对它应用 (b) 和上述 $r$，得到边的和
$$
\sum_{x\in H\backslash G}(1,\ s(x)g\,s(xg)^{-1}).
$$
在 $H_{\rm ab}$ 中把加法改写为乘法便是所给公式。积的顺序在交换化中无关；且它来自已证明独立于代表的 $\theta_1$，故定义了所需转移。

---

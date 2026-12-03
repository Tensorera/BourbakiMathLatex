## 题面

设 $u: \mathbf{C} \to \mathbf{C}'$ 为 A-复形的一个态射， $\mathbf{P}$ 为一个投射 A-模， $n$ 为一个整数 $\geqslant 0$ ，

$$
h: \mathrm{P} \rightarrow \mathrm{H} _ {n} (\text { Con } (u))
$$

一个 A-同态。证明存在一个复形 $\tilde{C}$ 、复形的一个正合列

$$
0 \to \mathbf {C} \xrightarrow {i} \tilde {\mathbf {C}} \to \mathbf {P} (- n) \to 0
$$

以及一个态射 $\tilde{u}:\tilde{\mathbf{C}}\to \mathbf{C}'$ ，使得 $\tilde{u}\circ i = u$ ，并且态射 $\mathbf{C}(i):\mathrm{Con}(u)\to \mathrm{Con}(\tilde{u})$ （由 $i$ 诱导）满足以下性质：

α) 映射 $\mathrm{H}_{p}(\mathrm{C}(i)) : \mathrm{H}_{p}(\mathrm{Con}(u)) \to \mathrm{H}_{p}(\mathrm{Con}(\tilde{u}))$ 对 $p \neq n, n + 1$ 是双射的；

β) 存在一个正合列

$$
0 \rightarrow \mathrm{H} _ {n + 1} (\operatorname{Con} (u)) \xrightarrow {\mathrm{H} _ {n + 1} (\mathbf {C} (i))} \mathrm{H} _ {n + 1} (\operatorname{Con} (\tilde {u})) \rightarrow \mathrm{P} \xrightarrow {h} \mathrm{H} _ {n} (\operatorname{Con} (u)) \xrightarrow {\mathrm{H} _ {n} (\mathbf {C} (i))} \mathrm{H} _ {n} (\operatorname{Con} (\tilde {u})) \rightarrow 0.
$$

## 解答

由 $P$ 的投射性，把 $h$ 提升到锥的循环，记为 $p\mapsto(a(p),b(p))$。于是 $da=0$，$d'b=ua$。取 $\tilde C=C\oplus P(-n)$ 作为分次模，令新生成分量中 $p$ 的微分为 $-a(p)$，并令 $\tilde u(p)=-b(p)$。这些公式与原微分、原 $u$ 合并后给出复形和链映射。锥的包含逐次单射，商是集中于 $n+1$ 次的 $P$。商中的 $p$ 取提升 $(p,0)$，其锥微分正是 $(a(p),b(p))$，故同调连接映射为 $h$。该短正合列的长正合列给出 α) 和 β)。

---

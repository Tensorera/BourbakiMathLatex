## 题面

**第 4 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是 gl(V) 的可分解李子代数。设 q 是 g 的李子代数，其恒同表示半单。存在 $a \in \operatorname{Aut}_{e}(\mathfrak{g})$ 使 $a(\mathfrak{q})$ 含于命题 7 的子代数 m。（模仿命题 7 (ii) 的证明。）

## 解答

按命题 7 写 $\mathfrak g=\mathfrak m\ltimes\mathfrak n$，其中 $\mathfrak n=\mathfrak n_V(\mathfrak g)$，记沿 $\mathfrak n$ 的投影为 $\pi$。设 $L=\mathfrak q+\mathfrak n$。$\mathfrak q$ 的恒等模完全可约，故本身可分解；$\mathfrak n$ 的元素幂零，也可分解。所以由本节定理 1 推论 1，$L$ 可分解。又 $\mathfrak q\cap\mathfrak n$ 是在半单 $\mathfrak q$-模 $V$ 上由幂零算子作用的理想，故消去全部简单分量，只能为零。$L$ 的最大幂零性理想 $J$ 包含 $\mathfrak n$；若 $x=y+z\in J$（$y\in\mathfrak q,z\in\mathfrak n$），则 $y\in J\cap\mathfrak q=0$ 同理成立。因此 $J=\mathfrak n$。

令 $\mathfrak q_0=\pi(\mathfrak q)\subseteq L\cap\mathfrak m$。证明它在 $\mathfrak{gl}(V)$ 中约化。取 $V$ 的一条 $\mathfrak g$-组成旗，$\mathfrak n$ 消去各相邻商，而 $\mathfrak m$ 完全可约，故此旗可取 $\mathfrak m$-稳定的逐层补子。若 $y\in\mathfrak q$ 本身为半单矩阵，它在各相邻商上依然半单，与 $\pi(y)$ 在各商上的作用相同。因此由 $\mathfrak m$-稳定的分解，$\pi(y)$ 在 $V$ 上半单。又 $\mathfrak q_0\simeq\mathfrak q$ 是内在约化代数，且其中心来自 $\mathfrak q$ 的中心，而后者在 $V$ 上均半单。Weyl 定理与中心的同时半单分解遂给 $\mathfrak q_0$ 在 $V$ 上完全可约。

现在 $\mathfrak q,\mathfrak q_0$ 是 $L$ 中两个约化的 $\mathfrak n_V(L)$ 补子。命题 7（ii）的证明给这样的补子以来自 $\mathfrak n_V(L)$ 的伴随指数共轭：先在可解根基中用其下中心稳定项的指数共轭两个中心，再在公共中心化子中用 Levi–Malcev 共轭两个半单因子。这两步的指数元都在 $\mathfrak n_V(L)$ 中，第二步的中心化子的根基位于 $L$ 的根基，且指数元均为幂零矩阵。因此每个指数也定义 $\mathfrak g$ 的初等自同构；其乘积将 $\mathfrak q$ 送至 $\mathfrak q_0\subseteq\mathfrak m$。

---

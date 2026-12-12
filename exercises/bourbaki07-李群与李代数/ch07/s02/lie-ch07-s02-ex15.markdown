## 题面

**第 15 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 $k$ 无限。设 $\mathfrak{g}$ 是李代数，$\mathcal{C}_{\infty}\mathfrak{g}$ 是 $\mathfrak{g}$ 的升中心列之并，$x$ 是 $\mathfrak{g}$ 的元素。证明下列性质等价：

**(i)** $x$ 属于 $\mathfrak{g}$ 的每个嘉当子代数。

**(ii)** $x\in \mathfrak{g}^0 (y)$ 对一切 $y\in \mathfrak{g}$ 成立（即 $x\in \mathfrak{g}^0 (\mathfrak{g})$ ）。

**(iii)** $x \in C_{\infty}g.$

（蕴涵关系 (iii) $\Longrightarrow$ (ii) $\Longrightarrow$ (i) 是直接的。为证 (i) $\Longrightarrow$ (ii)，注意 (i) 等价于说 $x\in \mathfrak{g}^0 (y)$ 对每个正则元 $y$ （$\mathfrak{g}$ 中的）成立，并利用正则元在 Zariski 拓扑下于 $\mathfrak{g}$ 中稠密这一事实。为证 (ii) $\Longrightarrow$ (iii)，注意 $\mathfrak{n} = \mathfrak{g}^0 (\mathfrak{g})$ 在 $\mathfrak{g}$ 下稳定（§1 习题 5），并对 $\mathfrak{g}$ -模 $\mathfrak{n}$ 应用 Engel 定理；推出 $\mathfrak{n}$ 含于 $\mathcal{L}_{\infty}\mathfrak{g}$ 。）

## 解答

若 $x$ 在某阶上中心项，则足够次逐次取括号即为零，特别 $(\operatorname{ad}y)^N x=0$ 对每个 $y$ 成立，故 (iii)⇒(ii)。若 $x$ 满足 (ii)，则对任一 Cartan 子代数 $\mathfrak h$，它属于 $\mathfrak g^0(\mathfrak h)=\mathfrak h$，故 (ii)⇒(i)。

若满足 (i)，每个正则 $y$ 的 $\mathfrak g^0(y)$ 是 Cartan 子代数，所以 $(\operatorname{ad}y)^N x=0$ 对正则 $y$ 成立，可统一取 $N=\dim\mathfrak g$。左侧坐标是 $y$ 的多项式，正则集 Zariski 稠密，因此对所有 $y$ 都为零。这给 (i)⇒(ii)。

最后令 $L=\mathfrak g^0(\mathfrak g)$。由 §1 第 5 题，它在伴随作用下稳定；每个 $y$ 在 $L$ 上作用幂零。Engel 定理给 $L$ 的完整旗使所有伴随算子严格降低旗，故以 $L$ 中任一元素为起点，任意足够长的逐次括号都为零。这说明 $L\subseteq C_\infty\mathfrak g$，即 (ii)⇒(iii)。

---

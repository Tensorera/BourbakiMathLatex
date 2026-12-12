## 题面

**第 1 题**

设 $\mathrm{G}$ 是李群, $\phi: \mathrm{U} \to \mathrm{G}$ 是指数映射, 满足 $\mathbf{Z}\mathbf{U} \subset \mathbf{U}$, 且对所有 $\phi(rx) = \phi(x)^r$$x \in \mathbf{U}$ 和所有 $r \in \mathbf{Z}$ 有 . 若 $p > 0$, 则 $\phi$ 是从 $\mathrm{U}$ 到 $\phi(\mathrm{U})$ 的解析同构. (若 $\phi(x) = \phi(y)$, 则对所有  有 $\phi(p^n x) = \phi(p^n y)$, 从而 $n \in \mathbf{N}$$x = y$. 令 $\mathrm{W}$ 为 $0$$\mathrm{L}(\mathrm{G})$ 中 0 的一个开邻域, 使 $\phi^{-1}$ 在 $\phi(\mathrm{W})$ 上解析. 对所有 $s \in \phi(\mathrm{U})$, 存在 $n \in \mathbf{N}$ 及  中 s 的一个邻域 $\mathrm{V}$, 使 $s$$\phi(\mathrm{U})$$t \in \mathrm{V} \Rightarrow t^{p^n} \in \phi(\mathrm{W})$.)

## 解答

因为剩余特征为 $p>0$，$|p|<1$。若 $\phi(x)=\phi(y)$，整数幂关系给出 $\phi(p^j x)=\phi(p^j y)$；当 $j$ 足够大，这两点在指数的可逆单位坐标域，故 $p^j x=p^j y$，从而 $x=y$。

固定 $s=\phi(x)$，选 $j$ 使 $p^j x$ 落入上述坐标域 $W$。在 $s$ 的一个环境开邻域内，$t^{p^j}$ 都在 $\phi(W)$，故
$$
t\longmapsto p^{-j}\bigl(\phi|_W\bigr)^{-1}(t^{p^j})
$$
是一个解析映射，且在 $\phi(U)$ 上等于 $\phi^{-1}$（由整数幂式与已证单射）。所以逆连续且有局部解析延拓。若需将像写成嵌入子流形，以上局部左逆的微分亦为 $D\phi$ 的左逆，故 $D\phi$ 分裂注入。以左逆为第一投影并以其导数核为补坐标，由逆函数定理，像局部为解析图。结合全局逆连续性，$\phi$ 是到其像的解析同构。

---

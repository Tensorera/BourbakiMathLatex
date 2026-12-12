## 题面

设 X 是一致空间，U 是它的一致结构，$\tilde{U}$ 是 $\mathfrak{P}(X)$ 上相应的一致结构（§ 1 习题 5）。

a) 证明映射 $x \to \{x\}$ 是一致空间 $X$ 到一致空间 $\mathfrak{P}(X)$ 的一个子空间上的同构。

b) 证明 $\widetilde{\mathcal{U}}$ 在集 $\mathfrak{F}(\mathbf{X})$（由 $\mathbf{X}$ 的非空闭子集组成）上诱导的一致结构是 Hausdorff 的，并且 $\widetilde{\mathcal{U}}$ 是经由映射 $\mathbf{M} \to \overline{\mathbf{M}}$ 从 $\widetilde{\mathcal{U}}$ 在 $\mathfrak{F}(\mathbf{X})$ 上诱导的一致结构取逆像而得。c) 证明映射 $(\mathbf{M}, \mathbf{N}) \to \mathbf{M} \cup \mathbf{N}$（从 $\mathfrak{P}(\mathbf{X}) \times \mathfrak{P}(\mathbf{X})$ 到 $\mathfrak{P}(\mathbf{X})$ 中）是一致连续的。

c) 设 Y 是另一个一致空间。若 $f: X \to Y$ 是一致连续映射，证明映射 $M \to f(M)$（从 $\mathfrak{P}(X)$ 到 $\mathfrak{P}(Y)$ 中）是一致连续的。

d) 设 $\mathfrak{M}$ 是集 $\mathfrak{F}(\mathbf{X})$（由 $\mathbf{X}$ 的非空闭子集组成）的紧子集，$\mathfrak{F}(\mathbf{X})$ 赋有由拓扑 $\mathfrak{C}(\tilde{\mathcal{U}})$（它由 $\tilde{\mathcal{U}}$ 诱导）诱导的拓扑。证明集合 $\bigcup_{\mathbf{M} \in \mathfrak{M}} \mathbf{M}$ 在 $\mathbf{X}$ 中是闭的。

## 解答

**(a)** 取对称的基本邻近集 $V$。两个单点集 $\{x\},\{y\}$ 在 $\widetilde V$ 中当且仅当 $(x,y)\in V$，所以单点映射把原一致结构精确地拉回。

**(b)** 若两个闭集合不同，取 $x\in M\setminus N$（或交换两者），并取对称 $V$ 使 $V(x)\cap N=\varnothing$。则 $(M,N)\notin\widetilde V$，所以闭集子空间 Hausdorff。比较闭包映射两端的邻近集时，取对称 $W$ 满足 $W^2\subseteq V$。若 $M\subseteq W(N)$，则任取 $\bar M$ 的一点先用 $W$ 找到 $M$ 中一点，再用 $W(N)$ 条件找到 $N$ 中一点，得到 $\bar M\subseteq V(\bar N)$。反之若 $\bar M\subseteq W(\bar N)$，从 $M$ 的一点先找到 $W$-接近的 $\bar N$ 点，再找到 $W$-接近的 $N$ 点，得到 $M\subseteq V(N)$。两个方向都可交换 $M,N$。故拉回一致结构恰为 $\widetilde{\mathcal U}$。在全幂集上写此结论时，靶应包括空闭集，因为空集的闭包为空；若靶限于非空闭集合，源也相应限于非空子集。空集在两端都是隔离的。

**(c)** 若 $M,M'$ 相互包含于各自的 $V$-膨胀，且 $N,N'$ 也如此，则 $M\cup N,M'\cup N'$ 同样如此，因为 $V(M'\cup N')=V(M')\cup V(N')$。故取并一致连续。

**(d)** 对 $Y$ 的每个邻近集 $V$，由一致连续性选 $X$ 的 $W$，使 $(f\times f)(W)\subseteq V$。若 $(M,N)\in\widetilde W$，取像后有 $f(M)\subseteq V(f(N))$ 及反向包含，所以像映射一致连续。

**(e)** 设 $x$ 不在这族闭集的并中。对每个 $M\in\mathfrak M$，选对称 $W_M$ 使 $W_M^2(x)\cap M=\varnothing$。若 $(N,M)\in\widetilde W_M$，则 $N\cap W_M(x)=\varnothing$，否则通过 $N$ 中该点可在两步内从 $x$ 到达 $M$。这些 $\widetilde W_M$-球的内部覆盖 $\mathfrak M$，由紧性取有限子覆盖。相应有限个 $W_M$ 的交在 $x$ 处给出的邻域与 $\bigcup_{N\in\mathfrak M}N$ 不交。因此并是闭集。

---

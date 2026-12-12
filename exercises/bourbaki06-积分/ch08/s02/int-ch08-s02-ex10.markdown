## 题面

设 $\mathbf{G}$ 为局部紧群，$\mathbf{E}$ 为分离的局部凸空间，$\mathbf{E}'$ 为其对偶，$U$ 为 $\mathbf{G}$ 在 $\mathbf{E}$ 中的一个线性表示，它对弱化拓扑 $\sigma(\mathbf{E},\mathbf{E}')$ （$\mathbf{E}$ 上的）是连续的。假设 $\mathbf{E}$ 对 $\sigma(\mathbf{E},\mathbf{E}')$ 是拟完备的，从而 $U(\mu)$ 对每个测度 $\mu \in \mathcal{C}'(\mathbf{G})$ 都有定义。证明双线性映射 $(\mu,x) \mapsto U(\mu) \cdot x$ 关于 $\mathcal{C}'(\mathbf{G})$ 的等度连续子集是亚连续的。

## 解答

以下以题设的弱拓扑作为 $E$ 的拓扑。对固定 $x\in E$、$a'\in E'$，有
$$
\langle U(\mu)x,a'\rangle=\int_G\langle U(s)x,a'\rangle\,d\mu(s).
$$
右边是 $\mu$ 的连续线性泛函，因而对 $\mu$ 分别连续。若 $M\subset\mathcal C'(G)$ 等度连续，则有紧集 $K\subset G$ 和常数 $C<\infty$，使 $|\int \varphi\,d\mu|\le C\|\varphi\|_{K}$ 对所有 $\mu\in M$、$\varphi\in\mathcal C(G)$ 成立。于是
$$
\sup_{\mu\in M}|\langle U(\mu)x,a'\rangle|
\le C\sup_{s\in K}|\langle U(s)x,a'\rangle|.
$$
右边是关于 $x$ 连续的半范数：在每个 $(s,0)$ 运用作用的联合弱连续性，再用 $K$ 的有限子覆盖，得到一个统一的弱邻域。故 $x\mapsto U(\mu)x$ 对 $\mu\in M$ 等度连续，这正是所求的亚连续性。

---

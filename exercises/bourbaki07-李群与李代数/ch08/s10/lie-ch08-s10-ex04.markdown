## 题面

**第 4 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $k = \mathbf{C}$。令 $G = \operatorname{Int}(\mathfrak{g}) = \operatorname{Aut}_0(\mathfrak{g})$，并令 $B$ 为 $G$ 的积分子群，其李代数 $\mathfrak{b}$ 是 $\mathfrak{g}$ 的 Borel 子代数。证明 $B$ 是 $\mathfrak{b}$ 在 $G$ 中的正规化子（使用§3的习题4和§5的习题11）。借助习题3推出 $G / B$ 是紧的。

## 解答

取 $\mathfrak b=\mathfrak h+\mathfrak n$ 的正根分解。积分子群 $B$ 包含 $H=\exp(\operatorname{ad}\mathfrak h)$ 和 $N=\exp(\operatorname{ad}\mathfrak n)$，且 $B=HN$（§3 第 4 题）。$B$ 保持自身李代数，故包含在所论正规化子中。

若 $u\in G$ 保持 $\mathfrak b$，则 $u(\mathfrak h)$ 是 $\mathfrak b$ 的 Cartan 子代数。先乘一个 $N$ 中元素可使它等于 $\mathfrak h$，因为可解 Borel 的 Cartan 子代数由 $\exp(\operatorname{ad}[\mathfrak b,\mathfrak b])$ 共轭。于是可设 $u$ 保持 $\mathfrak h$。作为 $\operatorname{Aut}_0(\mathfrak g)$ 的元素，它在根系上诱导 Weyl 群元素。又它保持 $\mathfrak b$，故保持正根集，Weyl 群中只有恒等元如此。所以它逐点固定 $\mathfrak h$，并在各根空间上的缩放因子由简单根上的非零数决定。取这些数的复对数，因简单根是 $\mathfrak h^*$ 的基，可用一个 $\exp(\operatorname{ad}h)$ 实现这些因子。于是 $u\in HN=B$，证明正规化子等式。

Borel 子代数在 $G$ 下构成一个轨道，按第 3 题在 Grassmann 流形中是紧集 $X$。轨道映射诱导 $G/B\to X$ 的连续双射，也为同胚。具体地，对 $G$ 中任一单位元邻域 $O$，选相对紧邻域 $V$ 使 $\bar V^{-1}\bar V\subseteq O$。由 $G$ 第二可数，$X$ 可由可数个 $\bar V\mathfrak b$ 的平移覆盖。这些集合紧且闭，$X$ 为 Baire 空间，故其中之一有内点。平移回去，再用某 $v\in\bar V$ 将内点送到基点，得 $O\mathfrak b$ 包含基点的邻域。因此轨道映射开，所述连续双射为同胚。所以 $G/B$ 紧。

---

## 题面

设 $(\mathrm{E}_{\alpha})_{\alpha\in\mathrm{A}}$ 是一个局部凸 Hausdorff 空间族，E 是一个向量空间，且对每个 $\alpha\in A$，设 $f_{\alpha}$ 是一个从 $E_{\alpha}$ 到 E 中的线性映射。在 E 上考虑使诸函数 $f_{\alpha}$ 连续的最细局部凸拓扑 T（II, 第 27 页）；假设 T 是 Hausdorff 的，并用 $E_{\alpha}^{\prime}$ 表示 $E_{\alpha}$ 的对偶，用 $E^{\prime}$ 表示赋以 T 的 E 的对偶。证明：若对每个 $\alpha\in A$，$E_{\alpha}$ 的拓扑与 $\tau(\mathrm{E}_{\alpha},\mathrm{E}_{\alpha}^{\prime})$ 相同，则拓扑 T 与 $\tau(\mathrm{E},\mathrm{E}^{\prime})$ 相同。

## 解答

每个转置 $f_\alpha':E'\to E_\alpha'$ 对相应的弱拓扑连续，因为对任意 $x\in E_\alpha$，$\langle x,f_\alpha'u\rangle=\langle f_\alpha x,u\rangle$。故每个绝对凸弱紧集 $K\subset E'$ 的像 $f_\alpha'(K)$ 绝对凸弱紧。Mackey 半范数满足 $p_K(f_\alpha x)=p_{f_\alpha'(K)}(x)$，它按假设在 $E_\alpha$ 上连续。因此所有 $f_\alpha$ 在目标赋 $\tau(E,E')$ 时连续。$T$ 的最细性给 $\tau(E,E')\le T$，而 $T$ 与该对偶相容，故 $T\le\tau(E,E')$。

---

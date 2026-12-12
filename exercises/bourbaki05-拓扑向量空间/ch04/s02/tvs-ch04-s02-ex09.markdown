## 题面

设 $(\mathrm{E}_{\alpha})_{\alpha\in\mathrm{A}}$ 是包含于同一向量空间中的一族 Hausdorff 局部凸空间，它对于关系 $\supset$ 是有向的，并且当 $E_{\beta} \subset E_{\alpha}$ 时，$E_{\beta}$ 的拓扑比 $E_{\beta}$ 上由 $E_{\alpha}$ 的拓扑诱导的拓扑更细。设 E 是诸 $E_{\alpha}$ 的交，带上一个由诸 $E_{\alpha}$ 的拓扑在 E 上诱导的拓扑取上确界所得的拓扑。证明：若每个 $E_{\alpha}$ 都是半自反的，则 E 是半自反的（考虑 E 的一个有界子集上的一个超滤子）。

## 解答

将 $E$ 对角嵌入 $\prod_\alpha E_\alpha$，其拓扑正是题给拓扑。为了刻画像，取对任意 $E_\gamma\subset E_\alpha$ 的包含映射 $i_{\gamma\alpha}:E_\gamma\to E_\alpha$，由假设连续。要求族 $(x_\alpha)$ 满足 $x_\alpha=i_{\gamma\alpha}x_\gamma$ 为闭条件。若它满足全部条件，则对任意 $\alpha,\beta$，存在 $\gamma$ 使 $E_\gamma\subset E_\alpha\cap E_\beta$，所以 $x_\alpha,x_\beta$ 在共同的代数环境中是同一向量。故所有相容族恰对应 $E$，从而 $E$ 是乘积的闭子空间。第 7 题给乘积半自反，闭子空间继承半自反性，得到结论。

---

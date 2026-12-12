## 题面

\* 设 $(\theta_{n})$ 是无理数序列，在区间 $\mathbf{I} = [\mathbf{o},\mathbf{i}]$（$\mathbf{R}$ 中的）内稠密。设 $\mathbf{I}_n$ 是把 $\mathbf{I}$ 的所有点 $0, \theta_1, \ldots, \theta_n$ 等同起来而得的商空间，$\varphi_n$ 是典范映射 $\mathbf{I} \to \mathbf{I}_n$。设 $\mathbf{X}$ 是含于 $\mathbf{I}$ 的有理数所成之集；则 $\varphi_n$ 在 $\mathbf{X}$ 上的限制是 $\mathbf{X}$ 到 $\varphi_n(\mathbf{X})$ 上的双射。设 $\mathcal{G}_n$ 是在 $\varphi_n(\mathbf{X})$ 上由 $\mathbf{I}_n$ 的拓扑诱导的拓扑经该双射的逆像。证明递减序列 $(\mathcal{G}_n)$（$\mathbf{X}$ 上的豪斯多夫拓扑序列）的下确界不是豪斯多夫拓扑。*

## 解答

每个 $I_n$ 是把有限闭集 $K_n=\{0,\theta_1,\dots,\theta_n\}$ 缩为一点所得的 Hausdorff 商：两不同类是两个不交的闭紧集，可在区间中用不交开集分离，并缩成饱和开邻域（商映射闭，因为闭集的饱和至多再并 $K_n$）。故子空间 $\varphi_n(X)$ 及 $\mathcal G_n$ 都 Hausdorff。识别更多点给连续的 $I_n\to I_{n+1}$，限制到有理像可知 $\mathcal G_n$ 递减。

若 $U$ 是交拓扑下 $0$ 的开邻域，则对每个 $n$，它包含 $K_n$ 的某个实开邻域的全部有理点；这是把含 $\varphi_n(0)$ 的子空间开集提升至 $I_n$ 再取逆像所得。因 $\{\theta_n\}$ 稠密，$U$ 在原有理区间中稠密。交拓扑的所有开集在原有理区间中开（每个商的限制均连续）。因此 $U$ 遇任何其他点的任一交拓扑开邻域。$0$ 与任取的非零有理点不能分离，所述下确界非 Hausdorff。

---

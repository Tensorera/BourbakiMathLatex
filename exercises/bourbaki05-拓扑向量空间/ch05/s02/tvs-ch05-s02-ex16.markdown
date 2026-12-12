## 题面

**a)** 设 $\Lambda$ 是递增映射 $\lambda : \mathbf{N} \to \mathbf{R}_{+}^{*}$ 组成的集；对每个整数 $n \geqslant 0$ 及每个 $\lambda \in \Lambda$，令 $\phi_{n}(\lambda) = \lambda(n)$。设 E 是所有满足下列条件的映射 $x: \Lambda \to \mathbf{C}$ 组成的集：对每个 $n \in \mathbf{N}$，有 $p_{n}(x) = \left( \sum_{\lambda \in \Lambda} |x(\lambda)|^{2} \phi_{n}(\lambda) \right)^{1/2} < +\infty$。证明 E 是一个向量空间，

且诸 $p_{n}$ 是定义一个自反 Fréchet 空间结构的半范数。

**b)** 设 $\mathbf{B}$ 是 $\mathbf{E}$ 中的一个有界集，并令 $\alpha_{n} = \sup_{x\in \mathbf{B}}p_{n}(x)$；设 $\lambda_0$ 是 $\Lambda$ 的一个元素，使得 $\lim_{n\to \infty}\lambda_0(n)^{-1}\alpha_n^2 = 0$。证明 $x(\lambda_0) = 0$（对所有 $x\in \mathbf{B}$），因而集 $\mathbf{B}$ 在 $\mathbf{E}$ 中不是完全的。

**c)** 设 $(\mathrm{U}_n)$ 是 E 中的凸均衡零邻域的一个可数基本系；若 $\mathrm{U}_n^\circ$ 关于 $\mathrm{E}'$ 上的强拓扑可度量化，则存在 E 中有界集的序列 $(\mathrm{B}_{nm})_{m\geqslant 0}$，使得诸集 $\mathbf{B}_{nm}^{\circ}\cap \mathbf{U}_n^\circ$ 构成 $\mathbf{U}_n^\circ$ 中 0 关于强拓扑的一个基本邻域系。由 $b$ ) 推出：存在一个整数 $n$，使得 $\mathrm{U}_n^\circ$ 关于强拓扑不可度量化（利用 III, p. 38 的习题 5）。

## 解答

**a)** 权正且逐项递增，$E$ 是加权 Hilbert 空间 $H_n$ 的交，诸范数递增。各坐标连续，各完备空间中的 Cauchy 极限逐坐标一致，得 Fréchet 完备性。再把 $E$ 对角嵌入 $\prod_n H_n$，其像由不同指标的同名坐标相等的闭条件给出。$E$ 的弱拓扑由各 Hilbert 弱拓扑诱导，因为任何连续型被某个 $p_n$ 控制并可延拓至 $H_n$。故每个闭有界绝对凸集在积弱拓扑下是闭集，并包含于弱紧 Hilbert 球的积，从而弱紧。闭有界绝对凸集弱紧的 Fréchet 空间自反。

**b)** $\lambda_0(n)|x(\lambda_0)|^2\le p_n(x)^2\le\alpha_n^2$，取极限即得所求消失。总能选递增的 $\lambda_0$ 使它增长快于 $(n+1)\alpha_n^2$。非零连续坐标型因此消去 $B$，所以 $B$ 非完全。

**c)** 对固定的 $n$，若 $U_n^\circ$ 可度量，则可从强拓扑的邻域基中选出可数个 $B_m^\circ\cap U_n^\circ$ 为其零邻域基（可适当缩放及取有界集有限并）。对这个可数有界集族同时选 $\lambda_0$，使 $\lambda_0(k)\ge(k+1)\max_{m\le k}\sup_{x\in B_m}p_k(x)^2$ 且为正递增。则所有 $B_m$ 均在 $\lambda_0$ 坐标上消失。连续的坐标线性型可取一个非零充分小的倍数而属于 $U_n^\circ$；它随后属于每个 $B_m^\circ\cap U_n^\circ$。这与强拓扑 Hausdorff 矛盾。实际上证明了每一个这样的极集都不可度量。

---

## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 和 F 是局部凸空间。映射 $u \in \mathcal{L}(\mathrm{E};\mathrm{F})$ 称为弱紧的，如果它是从 E 到赋有拓扑 $\sigma(\mathrm{F},\mathrm{F}')$ 的 F 的紧映射。

**a)** 弱紧映射构成一个子空间 $\mathcal{L}^{\mathrm{fc}}(\mathrm{E};\mathrm{F})$，它是 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 的子空间。设 $\mathrm{E}_1$ 、$\mathrm{F}_1$ 是局部凸空间，$f\in \mathcal{L}(\mathrm{E}_1;\mathrm{E})$，$g\in \mathcal{L}(\mathrm{F};\mathrm{F}_1)$ 且 $u\in \mathcal{L}(\mathrm{E};\mathrm{F})$；若 $u$ 是弱紧的，则 $g\circ u\circ f$ 亦然。

**b)** 我们有 $\mathcal{L}^{c}(\mathrm{E};\mathrm{F})\subset\mathcal{L}^{\mathrm{fc}}(\mathrm{E};\mathrm{F})$ 。若 E 是无限维自反巴拿赫空间，则 E 的恒同映射是弱紧的但不是紧的。

## 解答

**a)** 两个弱紧算子各有零邻域的像包含于弱紧集。取这两个邻域的交，其和算子的像落在两弱紧集的和中；此和是紧积在弱连续加法下的像，故弱紧。标量倍数同样成立。对复合，连续 $f$ 将某个零邻域送入 $u$ 的所选邻域，连续线性 $g$ 对弱拓扑仍连续，故将 $u$ 的弱紧闭包送为弱紧集。

**b)** 强紧集在较弱的弱拓扑下仍紧，故有包含关系。自反 Banach 空间的闭单位球弱紧，故恒等弱紧；无限维时单位球范数不紧，故恒等不紧。

---

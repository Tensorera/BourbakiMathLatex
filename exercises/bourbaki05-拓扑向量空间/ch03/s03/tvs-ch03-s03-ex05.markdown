## 题面

设 $(\mathrm{E}_{\alpha})_{\alpha\in\mathrm{A}}$ 是一族局部凸空间，E 是一个向量空间（与诸 $E_{\alpha}$ 有相同的标量基域），且对每个 $\alpha\in A$ ，设 $h_{\alpha}$ 是从 $E_{\alpha}$ 到 E 中的一个线性映射。在 E 上赋以使诸 $h_{\alpha}$ 连续的最细局部凸拓扑（II, 第 27 页）。对每个 $\alpha \in \mathrm{A}$ ，设 $\mathfrak{S}_{\alpha}$ 是 $\mathrm{E}_{\alpha}$ 的有界子集的一个族，并设 $\mathfrak{S}$ 是诸族 $h_{\alpha}(\mathfrak{S}_{\alpha})$ （$\mathrm{E}$ 的有界子集的族）的并。在这些条件下证明：对每个局部凸空间 $\mathrm{F}$ ，$\mathfrak{S}$ -拓扑在 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 上是使线性映射 $u\mapsto u\circ h_{\alpha}$ （从 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 到 $\mathcal{L}_{\mathfrak{S}_{\alpha}}(\mathrm{E}_{\alpha};\mathrm{F})$ 中）都连续的最粗拓扑。特别地，若 $\mathrm{E}$ 是族 $(\mathrm{E}_{\alpha})_{\alpha \in \mathrm{A}}$ 的拓扑直和（II, 第 29 页, 定义 2）（每个 $\mathrm{E}_{\alpha}$ 与 $\mathrm{E}$ 的一个子空间等同），则乘积空间 $\prod_{\alpha \in \mathrm{A}}\mathcal{L}_{\mathfrak{S}_{\alpha}}(\mathrm{E}_{\alpha};\mathrm{F})$ 典范地同构于空间 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$ ，

其中 $\mathfrak{S}$ 是诸 $\mathfrak{S}_{\alpha}$ 在 $\mathfrak{P}(\mathrm{E})$ 中的并。

## 解答

记 $r_\alpha(u)=u\circ h_\alpha$。对 $B\in\mathfrak S_\alpha$，条件 $r_\alpha(u)(B)\subset V$ 等价于 $u(h_\alpha(B))\subset V$。所有这样的 $h_\alpha(B)$ 恰好是 $\mathfrak S$ 的控制集，所以两边所生成的零邻域系完全相同，得到最粗性。特别在直和情形，每族连续线性映射 $(u_\alpha)$ 唯一地给出直和上的线性映射 $u$，并由直和的最终局部凸拓扑得到其连续性。这给出线性双射。而该映射与逆映射连续，正是由刚证的最粗拓扑性质与乘积拓扑定义。

---

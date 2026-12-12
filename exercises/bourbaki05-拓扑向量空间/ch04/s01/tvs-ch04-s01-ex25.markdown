## 题面

**a)** 证明：每个实（相应地，复）Banach 空间都等距于形如 $\mathcal{C}(\mathbf{S};\mathbf{R})$（相应地，$\mathcal{C}(\mathbf{S};\mathbf{C})$）的 Banach 空间的一个闭向量子空间，这种空间由定义在一个紧空间 S 上的所有实（相应地，复）连续函数组成（GT, X, § 4, No. 1）（利用 IV, 第 7 页 的公式 (3)）。

**b)** 由 a) 推出：每个 Hausdorff 局部凸空间 E 都同构于形如 $\mathcal{C}_{c}(\mathrm{L};\mathbf{R})$（相应地，$\mathcal{C}_{c}(\mathrm{L};\mathbf{C})$）的局部凸空间的一个子空间（GT, X, § 1, No. 6）。特别地，每个 Fréchet 空间都同构于一个空间 $\mathcal{C}_{c}(\mathrm{L};\mathbf{R})$（相应地，$\mathcal{C}_{c}(\mathrm{L};\mathbf{C})$）的闭子空间，其中 L 是局部紧且可分的。

## 解答

**(a)** 令 $S$ 为 Banach 对偶 $E'$ 的闭单位球，赋 $\sigma(E',E)$。Alaoglu 定理保证它紧。映射 $J(x)(u)=u(x)$ 取值于 $C(S;\mathbb K)$，且由 Hahn–Banach $\sup_{u\in S}|u(x)|=\|x\|$，故等距。$E$ 完备，像闭。

**(b)** 取定义 $E$ 拓扑的一族连续半范数 $p$，令 $E_p$ 为 $E/\ker p$ 的 Banach 完备化。取自然求值映射 $E\to\prod_p E_p$，它单射且是拓扑嵌入，因为各范数的拉回正是 $p$。把 (a) 给出的紧空间记为 $S_p$，并令 $L=\coprod_p S_p$。这是局部紧 Hausdorff 空间，任一紧集只遇到有限个分量，故 $C_c(L;\mathbb K)$ 的紧收敛拓扑恰对应于 $\prod_p C(S_p;\mathbb K)$ 的乘积拓扑。于是得到所需嵌入。对 Fréchet 空间，可取可数个 $p$，所得 $L$ 是 $\sigma$ 紧的，且嵌入像因 $E$ 完备而闭。

题末“可分”对一般 Fréchet 空间需改为“$\sigma$ 紧”，或者补充 $E$ 可分的假设。确实，若 $L$ 有可数稠密子集，连续函数由在该子集上的值唯一确定，所以 $C_c(L;\mathbb K)$ 的基数至多为连续统；取指标集 $I$ 基数大于连续统的 Banach 空间 $\ell^2(I)$，它不可能嵌入其中。若 $E$ 可分，则每个 $E_p$ 可分，因而其对偶单位球在弱星拓扑下紧可度量。此时上述可数个分量的拓扑和确实可分。

---

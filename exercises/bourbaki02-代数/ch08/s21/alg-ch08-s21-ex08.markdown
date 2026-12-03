## 题面

设 H 与 F 是 G 的子群，S 是 G 的一个子集，使得 G 是诸双陪集 FsH 的不交并。设 $(N,\sigma)$ 是 H 的一个表示。对 $s\in G$，令 $H_{s}=F\cap sHs^{-1}$，并用 $\sigma_{s}$ 表示 $H_{s}$ 在 N 中的由 $\sigma_{s}(x)=\sigma(s^{-1}xs)$ 定义的表示。

a) 证明表示 $\operatorname{Res}_{\mathrm{F}}^{\mathrm{G}}(\operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\sigma))$ 同构于诸表示 $\operatorname{Ind}_{\mathrm{H}_{s}}^{\mathrm{F}}(\sigma_{s})$（$s \in S$）的直和。（把表示 $\operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\sigma)$ 记作 $(\mathrm{M}, \pi)$。空间 M 可与诸 $\pi(x)\mathrm{N}$（$x \in G/H$）的直和等同。对 $s \in S$，设 $\mathrm{M}(s)$ 是 M 中由诸 $\pi(x)\mathrm{N}$（$x \in FsH$）生成的子空间。注意 $\mathrm{M}(s)$ 是诸子空间 $\pi(xs)\mathrm{N}$（$x \in F/H_{s}$）的直和，并由习题 5, b) 推出：作为 K[F]-模，$\mathrm{M}(s)$ 同构于 $\operatorname{Ind}_{\mathrm{H}_{s}}^{\mathrm{F}}(\sigma_{s})$。

b) 取 F = H（于是我们有 $H_{s} = H \cap sHs^{-1}$）。证明表示 $\operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\sigma)$ 不可约，当且仅当 $\sigma$ 不可约，并且对每个 $s \in G - H$，表示 $\sigma_{s}$ 与 $\operatorname{Res}_{\mathrm{H}_{s}}^{\mathrm{H}}(\sigma)$ 的支集（VIII, 第 66 页）不相交（“麦基判别法”：应用 a) 与弗罗贝尼乌斯互反律）。

c) 假设 H 是正规的；这时 $\operatorname{Ind}_{\mathrm{H}}^{\mathrm{G}}(\sigma)$ 不可约当且仅当 $\sigma$ 不可约，且不与其共轭 $\sigma \circ \operatorname{int}(g)$（$g \in G - H$）中的任何一个同构。

## 解答

a) 诱导模按 $G/H$ 陪集分量分解，$F$ 的各轨道恰对应 $FsH$。取代表 $s$，该轨道基点分量 $s\otimes N$ 的稳定子为 $H_s$，其作用由 $h\mapsto\sigma(s^{-1}hs)$ 给出。习题 5(b) 将该轨道直和识别为所求诱导模，再对各双陪集取直和。

b) 由 Frobenius 互反，诱导模自同态空间维数为
$$
\sum_{s\in H\backslash G/H}
\dim_K\operatorname{Hom}_{H_s}(\operatorname{Res}_{H_s}^H\sigma,\sigma_s).
$$
恒等双陪集贡献 $\dim\operatorname{End}_H(\sigma)$。各模半单，且在代数闭域上简单模自同态为标量，故和为 $1$ 当且仅当恒等项为 $1$（$\sigma$ 不可约）而其他项为零（相应支集不交）。和为 $1$ 恰是诱导模不可约。判据与代表选取无关，故可对所有 $s\notin H$ 表述。

c) 若 $H$ 正规，$H_s=H$，其共轭表示和 $\sigma$ 同为不可约。支集不交就是不同构，代入 b)。

---

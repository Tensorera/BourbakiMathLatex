## 题面

用 $\mathcal{C}$（相应地，$\mathcal{D}$）表示有限长度 $\mathbf{Z}$-模（相应地，有限生成 $\mathbf{Z}$-模）的类所成之集。证明群同态 $\gamma_{\mathcal{D},\mathcal{C}}$（从 $\mathrm{K}(\mathcal{C})$ 到 $\mathrm{K}(\mathcal{D})$）是零同态。

## 解答

有限长 $\mathbb Z$ 模的每个组成因子都是某个素数 $p$ 对应的 $\mathbb Z/p\mathbb Z$。故 $\mathrm K(\mathcal C)$ 由这些类生成。在有限生成 $\mathbb Z$ 模的范畴中有短正合列
$$
0\longrightarrow \mathbb Z\xrightarrow{\ p\ }\mathbb Z
\longrightarrow\mathbb Z/p\mathbb Z\longrightarrow0.
$$
因此在 $\mathrm K(\mathcal D)$ 中 $[\mathbb Z/p\mathbb Z]=[\mathbb Z]-[\mathbb Z]=0$。所有生成元都映到零，故自然同态为零。

---

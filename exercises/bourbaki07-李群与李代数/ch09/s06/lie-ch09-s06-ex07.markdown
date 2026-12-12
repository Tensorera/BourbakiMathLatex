## 题面

**第 7 题**

设 $\mathbf{K}$ 是一个连通紧李群。

**a)** 设 $f: K \to G$ 是一个核为有限的满同态。证明同态 $\mathrm{H}(f^{*}) : \mathrm{H}(\mathrm{G}) \to \mathrm{H}(\mathrm{K})$ 是一个同构。

**b)** 证明代数 $\mathrm{H}(\mathrm{G}\times\mathrm{K})$ 可典则地与斜张量积 $\mathrm{H}(\mathrm{G})^{g}\otimes\mathrm{H}(\mathrm{K})$ 等同。

**c)** 由 a) 与 b) 推出，作为代数，$\mathrm{H}(\mathrm{G})$ 同构于 $\mathrm{H}(\mathrm{C}(\mathrm{G})_{0})^{g}\otimes\mathrm{H}(\mathrm{D}(\mathrm{G}))$。证明代数 $\mathrm{H}(\mathrm{C}(\mathrm{G})_{0})$ 同构于 $\wedge(\mathfrak{c}^{*})$，其中 $\mathfrak{c}=\mathrm{L}(\mathrm{C}(\mathrm{G}))$。

## 解答

**a)** 有限核满射 $f$ 的微分是李代数同构，并与两群的伴随作用相容。由于 $f$ 满射，它诱导交错不变代数的同构。由习题 4 e) 的同构与取单位元处值的自然性，这一同构就是 $H(f^*)$。

**b)** 直接和的外积典则分解为
$$
\Lambda((\mathfrak g\oplus\mathfrak k)^*)
\simeq \Lambda(\mathfrak g^*)\,\widehat\otimes\,\Lambda(\mathfrak k^*),
$$
其中斜张量积的乘法符号是将第二因子的齐次元交换过第一因子的齐次元时产生的 Koszul 符号。$G,K$ 分别作用在各自因子；独立 Haar 平均表明 $G\times K$ 不变部分正是各自不变部分的张量积。再用习题 4 e) 即得上同调代数的所列等同。

**c)** 乘法 $C(G)_0\times D(G)\to G$ 是群态射，微分由紧李代数的中心与导代数直和给出同构，故态射满射而核有限。应用 a)、b)。中央环面的伴随作用平凡，故其上同调由习题 4 e) 为整个 $\Lambda(\mathfrak c^*)$。

---

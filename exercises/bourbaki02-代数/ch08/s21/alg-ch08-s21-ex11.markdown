## 题面

设 A 与 H 是 G 的子群。假设 A 是交换的且是正规的，并且 G 是 H 与 A 的半直积。群 H 作用在 $\widehat{\mathrm{A}} = \mathrm{Hom}(\mathrm{A}, \mathrm{K}^{*})$ 上；取定代表系 $(\alpha_{i})_{i \in \widehat{\mathrm{A}}/\mathrm{H}}$（H 在 $\widehat{A}$ 中的轨道的代表系）。对 $i \in \widehat{A}/H$，设 $H_{i}$ 是 $\alpha_{i}$ 在 H 中的稳定子，并令 $G_{i} = AH_{i}$。对每个不可约表示 $\sigma$（$H_{i}$ 的不可约表示），定义表示 $\rho_{i,\sigma}$（$G_{i}$ 的一个表示）：令 $\rho_{i,\sigma}(ah) = \alpha_{i}(a)\sigma(h)$（对 $a \in A$ 与 $h \in H$）。证明诸表示 $\operatorname{Ind}_{G_{i}}^{G}(\rho_{i,\sigma})$（$i \in \widehat{A}/H$，$\sigma \in \widehat{H}_{i}$）都是不可约的且两两不同构，并且用这种方法我们得到 G 的全部不可约表示（应用习题 9）。

## 解答

稳定性 $\alpha_i(hah^{-1})=\alpha_i(a)$ 使给定公式保乘法，且其 $H_i$-限制不可约。诱导后对 $A$ 的各陪集分量使用不同的共轭特征，每个分量是完整同型分量，且 $G$ 传递置换。任一非零子模按 $A$ 的中心投影分解，并在某分量上给稳定子的不变子空间；原 $\sigma$ 不可约使它含整块，再由传递性得全模。所以诱导不可约。不同 $i$ 的 $A$-支集不同；同 $i$ 时同构须识别 $\alpha_i$ 分量的 $H_i$-作用，故须同一 $\sigma$。反过来，给 $G$ 的不可约，习题 9 把它诱导自任一完整同型分量稳定子，选其类型为 $\alpha_i$。在分量上 $A$ 以 $\alpha_i$ 作用，稳定子的其余作用必给 $H_i$ 的一个不可约表示，故全部出现。

---

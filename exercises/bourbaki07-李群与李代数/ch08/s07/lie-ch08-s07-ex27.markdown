## 题面

**第 27 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\Omega = \mathrm{P} / \mathrm{Q}$。若 $\omega \in \Omega$，且 $\mathrm{E}$ 是 $\mathfrak{g}$-模，则以 $\mathrm{E}_{\omega}$ 表示 $\mathrm{E}^{\lambda}$ 时的 $\lambda \in \omega$ 的直和。有 $\mathrm{E} = \bigoplus_{\omega \in \Omega} \mathrm{E}_{\omega}$。

**a)** 证明 $E_{\omega}$ 是 E 的 g-子模。有 $(\mathrm{E}^{*})_{\omega} = (\mathrm{E}_{-\omega})^{*}$ 且

$$
(\mathrm{E} \otimes \mathrm{F}) _ {\omega} = \bigoplus_ {\alpha + \beta = \omega} \mathrm{E} _ {\alpha} \otimes \mathrm{F} _ {\beta}
$$

若 F 是另一个 g-模。

**b)** 令 $\chi\in\mathrm{Hom}(\varOmega,k^{*})=\mathrm{Ker}(\mathrm{T}_{\mathrm{P}}\to\mathrm{T}_{\mathrm{Q}})$。将 $\chi$ 与 $f:\mathrm{G}\to\mathrm{Aut}_{e}(\mathfrak{g})$ 的核中的一个元素相识别，参见~习题26 e)。证明 $\chi$ 在 $E_{\omega}$ 上的作用是比值为 $\chi(\omega)$ 的伸缩。

**c)** 当 $\mathrm{E}_{\omega}$ 时，$\mathfrak{g} = \mathfrak{sl}(2,k)$ 是什么？

## 解答

**a)** 根算子只把权移一个 $Q$ 中的元素，所以各陪集分量为子模。对偶取权的负，张量使权相加，给两个公式。

**b)** 所给特征在各陪集上恒定，公式就是习题 26(b) 的逐权作用。

**c)** 对 $\mathfrak{sl}_2$，以基本权为单位，$P=\mathbf Z$，$Q=2\mathbf Z$。两分量由偶权、奇权组成，分别是偶数、奇数最高权的所有单直和因子的和。

---

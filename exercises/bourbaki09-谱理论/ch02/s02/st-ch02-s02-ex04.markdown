## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

若 G 是紧的且 $\widehat{G}$ 有一个无限阶元素，则存在一个从 R 到 G 的非平凡连续同态。（由于 R 是可除的，存在一个从 $\widehat{G}$ 到 R 的非平凡同态。）

## 解答

设 $\gamma\in\widehat G$ 为无限阶元素。定义 $\mathbf Z\gamma\to\mathbf R$ 把 $\gamma$ 送到 $1$。由 $\mathbf R$ 的可除性，这个同态延拓为 $u:\widehat G\to\mathbf R$。$\widehat G$ 离散，故 $u$ 连续。对偶同态 $\widehat u:\mathbf R\simeq\widehat{\mathbf R}\to\widehat{\widehat G}\simeq G$ 由
$$
\gamma'(\widehat u(t))=\exp(2\pi i\,t u(\gamma'))
$$
给出。它连续，并在 $\gamma'=\gamma$ 处产生非恒定特征标，故为非平凡同态。

---

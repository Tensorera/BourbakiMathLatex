## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 p 为素数。群 $Q_{p}$ 不是紧群与离散群的乘积。（$Q_{p}$ 的每个紧子群都具有形式 $p^{n}Z_{p}$（对某个整数 $n \in Z$）。）

## 解答

若 $K$ 是 $\mathbf Q_p$ 的非零紧子群，则 $K$ 有界，故 $K$ 中非零元素的 $p$ 进赋值有最小值 $n\in\mathbf Z$。取 $x\in K$ 达到此值。由于整数在 $\mathbf Z_p$ 中稠密且 $K$ 闭，$x\mathbf Z_p=p^n\mathbf Z_p$ 包含于 $K$。最小值的定义给出反向包含。因此 $K=p^n\mathbf Z_p$。平凡紧子群另外为 $\{0\}$。

若 $\mathbf Q_p\simeq K\times D$ 且 $K$ 紧、$D$ 离散，则 $K$ 的像是开群，因而非零，必为某个 $p^n\mathbf Z_p$。商 $\mathbf Q_p/p^n\mathbf Z_p$ 非零，且为挠群，因为对任意 $x\in\mathbf Q_p$，乘足够大的 $p$ 的幂便落在 $p^n\mathbf Z_p$ 中。故 $D$ 是非零挠群，这与 $\mathbf Q_p$ 的加法群无挠、而 $D$ 嵌入其中矛盾。

---

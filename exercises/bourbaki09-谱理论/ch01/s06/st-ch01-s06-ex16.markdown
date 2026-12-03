## 题面

设 X 为拓扑空间。设 $\mathcal{C}_{b}(\mathrm{X})$ 为 X 上有界连续复值函数所成的交换星代数。

**a)** 设 $\widehat{\mathrm{X}} = \mathrm{X}(\mathcal{C}_b(\mathrm{X}))$；空间 $\widehat{\mathrm{X}}$ 是一个紧空间，使得 $\mathcal{C}(\widehat{\mathrm{X}})$ 典范地等同于 $\mathcal{C}_b(\mathrm{X})$。

**b)** 映射 $j: X \to \widehat{X}$（把 x 对应到特征标 $f \mapsto f(x)$）是连续的。

**c)** 若 X 是完全正则的（TG，IX，第 8 页，定义 4），则 j 是 X 到 $\widehat{X}$ 的一个稠密子空间上的同胚。（为证 j 的像在 $\widehat{X}$ 中稠密，证明：在 $\widehat{X}$ 上连续且在 $j(\mathrm{X})$ 上为零的复值函数恒为零。）

**d)** 空间 $\widehat{X}$ 典范地等同于 X 的 Stone–Čech 紧化（TG，IX，第 9 页）。

## 解答

**a)** $C_b(X)$ 是交换含单位 $C^*$-代数。交换 Gelfand 定理给出紧 Hausdorff 特征空间 $\widehat X$，且变换 $f\mapsto\widehat f$ 是 $C_b(X)\to C(\widehat X)$ 的等距对合代数同构。

**b)** 弱星拓扑由各坐标 $\chi\mapsto\chi(f)$ 决定，而 $\widehat f(j(x))=f(x)$ 对所有 $f$ 连续，故 $j$ 连续。

**c)** 完全正则性使有界连续函数区分点并诱导 $X$ 的拓扑，所以 $j$ 是到其像上的同胚。若 $H\in C(\widehat X)$ 在 $j(X)$ 上为零，由 a) 有 $H=\widehat f$；于是 $f(x)=H(j(x))=0$ 对所有 $x$，故 $H=0$。在紧 Hausdorff 空间，若 $j(X)$ 的闭包为真子集，可用连续函数分离它与外点，矛盾。因此像稠密；这一步对一般 $X$ 也成立。

**d)** 对连续 $h:X\to K$（$K$ 紧 Hausdorff），拉回给出幺对合态射 $C(K)\to C_b(X)\simeq C(\widehat X)$，由特征拉回得到连续 $\widehat h:\widehat X\to K$。它在 $j(X)$ 上复现 $h$，且由稠密性唯一。故在 c) 的完全正则假设下，$(\widehat X,j)$ 满足 Stone–Čech 紧化的泛性质。对一般 $X$ 仍有以上延拓性质，但 $j$ 未必为嵌入，真正的 Hausdorff 紧化需在完全正则情形理解。

---

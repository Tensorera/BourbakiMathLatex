## 题面

设 $\rho: A \to B$ 是一个环同态。对于每个 A-模 $E$ ，证明图表

![题图](../../../../ConvertedLatex%28CH%29/02Algebra_ch1-ch3/images/part003_7dd43288.jpg)

是交换的。

## 解答

图的外矩形总是交换的，但对任意 $E$，图中向下的中间箭头未必存在，甚至未必能选到一个使右方小方块交换的映射。

先证外矩形。记 $c_E(x)(\varphi)=\varphi(x)$ 为双对偶评价，扩张的典范映射记作 $\iota$。对 $x\in E$、$\varphi\in E^*$、$b\in B$，由 (20)，沿上边再向右下行得到
$$
\bigl(\nu_{E^*}\iota(c_E(x))\bigr)(\varphi\otimes b)
=\rho(\varphi(x))b.
$$
沿左侧下行再走下边，即把 $c_{E_{(B)}}(1\otimes x)$ 用 $\nu_E$ 作转置，取值为
$$
c_{E_{(B)}}(1\otimes x)\bigl(\nu_E(\varphi\otimes b)\bigr)
=\nu_E(\varphi\otimes b)(1\otimes x)
=\rho(\varphi(x))b.
$$
因纯张量生成 $(E^*)_{(B)}$，这证明外矩形交换。

下面给出中间箭头的反例。取 $A=k[X,Y]$（$k$ 为域），$E=(X,Y)$，$B=A/E=k$。任一 $A$-线性 $\varphi:E\to A$ 都是乘以某个 $a\in A$：关系 $Y\varphi(X)=X\varphi(Y)$ 及 $X,Y$ 互素给出 $\varphi(X)=Xa,\ \varphi(Y)=Ya$。所以 $E^*$ 是秩一自由模，以包含 $i:E\hookrightarrow A$ 为基。所有 $\varphi$ 的值在 $E$ 中，在 $B$ 中变为零，故公式 (20) 给出 $\nu_E=0$，从而图底部的转置 $\nu_E^{\mathrm t}=0$。然而由于 $E^*$ 秩一自由，$\nu_{E^*}$ 是同构。特别地，令 $e^{**}$ 为满足 $e^{**}(i)=1$ 的泛函，则右方小方块沿上方再下行在 $e^{**}$ 的像，对 $i\otimes1$ 的取值为 $1$。沿任何中间竖箭头再经 $\nu_E^{\mathrm t}$ 都给出零，矛盾。

若额外假设 $\nu_E$ 为同构（例如 $E$ 有限生成投射），中间箭头可定义为 $(\nu_E^{\mathrm t})^{-1}\nu_{E^*}\iota$。这样右边方块按定义交换，左边方块则由外矩形和 $\nu_E^{\mathrm t}$ 的单射性得出。

---

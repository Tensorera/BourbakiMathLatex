## 题面

设 G 为一个局部紧群，H 为 G 的闭子群。对 $\xi\in H$，置 $\chi(\xi)=\Delta_{H}(\xi)\Delta_{G}(\xi)^{-1}$。把 H 看作通过平移在 G 上右作用。证明在 $\mathcal{K}^{\chi}(G)$ 上存在一个非零正线性型 I；除相差一个常数因子外，这样的线性型只有一个，而且它在左平移下不变。（使用命题 3，其中 X=G，并取 $\mu$ 为 G 的左 Haar 测度。）

## 解答

令 $\alpha$ 为 $G$ 的左 Haar 测度。按定义，对 $\xi\in H$，
\[
\delta(\xi)\alpha=\Delta_G(\xi)\alpha
=\chi(\xi)^{-1}\Delta_H(\xi)\alpha.
\]
所以由本节命题 3，存在唯一线性型 $I$ 满足 $I(f^\chi)=\int_Gf\,d\alpha$。命题 2 说明非负 $g\in\mathcal K^\chi(G)$ 可表示为非负 $f$ 的 $f^\chi$，故 $I$ 正；因 $\alpha\ne0$，$I$ 非零。左平移与 $f\mapsto f^\chi$ 交换，故 $I$ 左不变。

反之，任一这样的正线性型 $J$ 通过 $f\mapsto J(f^\chi)$ 给出 $G$ 上的非零左不变正测度（命题 2 的满射性保证非零）。由 Haar 唯一性，它与 $\alpha$ 成正比例，再用该满射性得到 $J$ 与 $I$ 成同一比例。

---

## 题面

设 $\mathbf{m}$ 是 $\mathrm{T}$ 上的向量测度，取值于 $\mathrm{F}$。试证：对每个数值函数 $f \geqslant 0$（下半连续且关于 $\mathbf{m}$ 本质可积的），有 $\int f d\mathbf{m} \in \mathrm{F}''$（利用第 IV 章 §1，第 1 号定理 1）。

## 解答

令 $\Phi=\{\varphi\in\mathcal K(T):0\le\varphi\le f\}$，它由取最大值递增有向。下半连续函数的积分定理给出对每个正测度 $\nu$，$\int f\,d\nu=\sup_{\varphi\in\Phi}\int\varphi\,d\nu$（可用紧支集连续函数从下逼近）。对 $z'\circ m$ 的正负部分分别应用，于是 $\langle m(\varphi),z'\rangle\to\int f\,d(z'\circ m)$。又 $\sup_\varphi|\langle m(\varphi),z'\rangle|\le\int f\,d|z'\circ m|<\infty$，所以 $\{m(\varphi)\}$ 在 $F$ 中有界。其在代数对偶中的弱闭包处于 $F''$（其极集的极对应强对偶的连续半范数），结论随之得到。

---

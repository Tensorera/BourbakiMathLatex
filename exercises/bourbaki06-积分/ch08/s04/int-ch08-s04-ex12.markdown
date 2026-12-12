## 题面

对 $t > 0$ 与 $x \in \mathbf{R}$ ，令 $F_t(x) = te^{-\pi t^2 x^2}$ 。设 $f \in \overline{\mathcal{H}(\mathbf{R})}$ 。证明 $f * F_t$ 一致地趋于 $f$ （当 $t$ 趋于 $+\infty$ 时）。（证明测度 $F_t(x) dx$ 满足 §2, No. 7 的引理 4 的条件，其中 $a = 0$ 。）

## 解答

这里 $\overline{\mathcal H(\mathbb R)}=C_0(\mathbb R)$。Gauss 积分与换元给出
$$
\int_{\mathbb R}F_t=1,\qquad
\int_{|x|\ge\delta}F_t(x)\,dx=\int_{|u|\ge t\delta}e^{-\pi u^2}\,du\longrightarrow0
$$
对每个 $\delta>0$ 成立。因此这族概率测度集中到原点，满足近似单位的条件。具体地，$f$ 有界且一致连续，故
$$
\|f*F_t-f\|_\infty
\le \sup_{|y|<\delta}\|f(\cdot-y)-f\|_\infty
+2\|f\|_\infty\int_{|y|\ge\delta}F_t(y)\,dy .
$$
先使 $\delta$ 小，再令 $t\to\infty$，得结论。

---

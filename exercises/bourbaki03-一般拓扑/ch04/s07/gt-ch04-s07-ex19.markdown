## 题面

设 $(\mathbf{I} + u_{t})_{t\in \mathbf{I}}$ 是 $\mathbb{R}$ 中的一个可乘族。对每个非空子集 $\mathbf{H}$ （ $\mathbf{I}$ 的），用 $v_{\mathbf{H}}$ 表示 $\prod_{i\in \mathbf{H}}u_i$ 。试证：族 $(v_{\mathbf{H}})_{\mathbf{H}\in \mathfrak{F}(\mathbf{I})}$ 在 $\mathbb{R}$ 中可和，并且

$$
\mathrm{I} + \sum_ {\mathbf {H}} v _ {\mathbf {H}} = \prod_ {i \in \mathbf {I}} (\mathrm{I} + u _ {i}).
$$

逆命题是否成立？

由此推出：若 $-\mathbf{I} < x < \mathbf{I}$ ，则 $\prod_{n=0}^{\infty} (\mathbf{I} + x^{2^n}) = \mathbf{I} / (\mathbf{I} - x)$ 。

## 解答

若“可乘”按本节乘法群 $\mathbf R^*$ 的意义理解，有限积网的极限有限且非零。由本节定理 4（有限多个负因子可单独取出）得 $\sum_i|u_i|<+\infty$。于是对有限 $J\subseteq I$，
\[
\sum_{\varnothing\ne H\subseteq J}|v_H|
=\prod_{i\in J}(1+|u_i|)-1
\le \exp\!\left(\sum_i|u_i|\right)-1 .
\]
任何有限个有限子集 $H$ 都包含于某个共同的有限 $J$，故 $(v_H)$ 绝对可和。对有限 $J$ 由分配律有
\[
1+\sum_{\varnothing\ne H\subseteq J}v_H=\prod_{i\in J}(1+u_i).
\]
令 $J$ 按包含扩大，由绝对可和性与有限子集的上述共尾性，得到题给恒等式。

反之，若 $(v_H)$ 在 $\mathbf R$ 中可和，则单点子族给出 $\sum_i|u_i|<\infty$。当所有因子非零时，定理 4 给出在 $\mathbf R^*$ 中可乘。当有零因子时，有限积网最终为零，故一般只在 $\mathbf R$ 中有极限。单个 $u_i=-1$ 即说明若要求乘法群意义的逆命题而允许零因子，它不成立。若题目的正向假设也允许极限为零，正向一般失败，例如无穷多个 $u_i=-1/2$ 的积趋零，而单点子族不可和。

最后取 $u_n=x^{2^n}$，$|x|<1$ 时 $\sum_n|u_n|<\infty$ 且因子都非零。有限非空的二进位位置集合 $H$ 唯一对应正整数 $k=\sum_{n\in H}2^n$，此时 $v_H=x^k$。恒等式遂给出 $\prod_{n\ge0}(1+x^{2^n})=1+\sum_{k\ge1}x^k=1/(1-x)$。

---

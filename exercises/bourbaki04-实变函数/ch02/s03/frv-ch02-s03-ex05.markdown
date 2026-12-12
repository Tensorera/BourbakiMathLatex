## 题面

设 $\mathbf{f}$ 是紧区间 $I = [0, a]$ 上的连续向量函数。试证：若在点 $\alpha_0 \in I$ 处存在 $\varepsilon > 0$ ，使得 $(\mathbf{f}(x) - \mathbf{f}(\alpha_0)) / |x - \alpha_0|^{1/2 + \varepsilon}$ 当 $x$ 趋于 $\alpha_0$ 时保持有界，则函数 $\mathbf{g}(\alpha) = \int_0^\alpha \mathbf{f}(x) dx / \sqrt{\alpha - x}$ 有导数，等于

$$
\frac {1}{\sqrt {\alpha_ {0}}} \mathbf {f} (\alpha_ {0}) - \frac {1}{2} \int_ {0} ^ {\alpha_ {0}} \frac {\mathbf {f} (x) - \mathbf {f} (\alpha_ {0})}{(\alpha_ {0} - x) ^ {3 / 2}} d x
$$

即：在点 $\alpha_0$ 处（当 $\alpha_0 > 0$ 时）取上值为导数，而当 $\alpha = 0$ 时导数为 0 。

当 $\mathbf{f}$ 是实函数 $\sqrt{\alpha_0 - x}$ 时，试证函数 $\mathbf{g}$ 在点 $\alpha_0$ 处有无穷导数。

## 解答

设 \(s=\alpha_0>0\)、\(F(x)=f(x)-f(s)\)，先分出 \(2f(s)\sqrt\alpha\)。余项记 \(J(\alpha)=\int_0^\alpha F(x)(\alpha-x)^{-1/2}dx\)。令 \(h=\alpha-s\)、\(d=|h|\)。在 \(x\le s-2d\) 上，核的差商绝对值至多 \(C(s-x)^{-3/2}\)，且逐点趋于 \(-\tfrac12(s-x)^{-3/2}\)。乘上 \(F(x)\) 后可积分，因为近 \(s\) 的界是 \(C(s-x)^{-1+\varepsilon}\)。由支配收敛，这部分差商得所需积分极限。从 \(s-2d\) 到两个上端点的剩余积分各为 \(O(d^{1+\varepsilon})\)，因为 \(\|F(x)\|=O(d^{1/2+\varepsilon})\)，而核在长度至多 \(3d\) 上的积分为 \(O(\sqrt d)\)。除以 \(h\) 后趋零。这证明 \(s>0\) 时的公式。

若 \(s=0\)，同一估计直接得到
\[
g(h)=2f(0)\sqrt h+O(h^{1+\varepsilon}).
\]
所以只有 \(f(0)=0\) 时才有题称的零右导数；常值 \(f=1\) 给出反例。

取 \(s>0\) 且 \(f(x)=\sqrt{s-x}\) 于 \(x\le s\)。若题中区间伸至 \(s\) 右侧，可在右侧取零作连续延拓。令 \(r=s-x\)。在 \(r\ge2d\) 上，乘上 \(F(x)=\sqrt r\) 的核差商为负，且绝对值至少为 \(c/r\)（由中值定理），故这部分的积分趋于 \(-\infty\)。在 \(r\le2d\) 上剩余两积分均为 \(O(d)\)，差商有界。这证明该差商趋于 \(-\infty\)，若 \(s\) 是右端点则理解为左侧结果。

---

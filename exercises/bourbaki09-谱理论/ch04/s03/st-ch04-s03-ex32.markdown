## 题面

设 $n \geqslant 1$ 是整数。我们用 $\Delta$ 表示 $\mathcal{D}'(\mathbf{R}^n)$ 上的拉普拉斯算子，它定义为

$$
\Delta (f) = - \sum_ {i = 1} ^ {n} \partial_ {i} ^ {2} f.
$$

设 u 是 $R^{n}$ 上的局部可积函数，使得 $\Delta(u)$ 是局部可积函数。

设 $v\in \mathcal{L}^{\infty}(\mathbf{R}^{n})$ 是由下式定义的函数：

$$
v (x) = \left\{ \begin{array}{l l} 0 & \text { if } u (x) = 0, \\ \overline {{u (x)}} / | u (x) | & \text { if } u (x) \neq 0. \end{array} \right.
$$

**a)** 对 $\varepsilon > 0$，令 $u_{\varepsilon} = (|u|^2 + \varepsilon^2)^{1/2}$ 。证明广义函数 $-\Delta(u_{\varepsilon}) - \mathcal{R}(\overline{u}/u_{\varepsilon} \Delta(u))$ 是正的。（先考虑 $u \in \mathcal{C}^{\infty}(\mathbf{R}^{n})$ 的情形，再用卷积处理一般情形。）

**b)** 广义函数 $-\Delta(|u|) - \mathcal{R}(v\Delta(u))$ 是正的（“加藤不等式”）。

## 解答

本题取正拉普拉斯 $\Delta=-\sum_j\partial_j^2$。在此约定下，(a)、(b) 中两个项之间应为加号。按原式可取正函数 $u=e^{-|x|^2}$，在原点的邻域内 $\Delta u>0$，使得 (b) 字面的分布为 $-2\Delta u<0$。

**(a)** 先设 $u$ 光滑，将其视为 $\mathbb R^2$ 值函数。对凸函数 $F_\varepsilon(a)=\sqrt{|a|^2+\varepsilon^2}$ 用二阶链式法则，得
$$
-\Delta F_\varepsilon(u)
=\operatorname{Re}\left[\frac{\bar u}{F_\varepsilon(u)}(-\Delta u)\right]
+\sum_j D^2F_\varepsilon(u)[\partial_j u,\partial_j u].
$$
末和非负，故 $-\Delta u_\varepsilon+\operatorname{Re}((\bar u/u_\varepsilon)\Delta u)\ge0$。实际上字面的 (a) 也被同一个 $u$ 在原点附近否定：两项在原点均严格为负。

一般情形取光滑近似恒等核，将 $u$ 和 $\Delta u$ 同时正则化。它们在局部 $L^1$ 分别收敛且微分与卷积交换。固定 $\varepsilon$ 时，$F_\varepsilon$ 为 Lipschitz 函数，故复合后仍局部 $L^1$ 收敛。系数 $\bar u/F_\varepsilon(u)$ 连续有界，取几乎处处收敛子列后，可由控制收敛和 $\Delta u$ 的局部 $L^1$ 收敛传递乘积项。对非负测试函数取极限即得修正的 (a)。

**(b)** 当 $\varepsilon\downarrow0$，$u_\varepsilon\to|u|$ 局部 $L^1$，而 $\bar u/u_\varepsilon\to v$ 几乎处处且模不超过一；因此 $(\bar u/u_\varepsilon)\Delta u\to v\Delta u$ 局部 $L^1$。从 (a) 在分布意义下取极限得到
$$
-\Delta|u|+\operatorname{Re}(v\Delta u)\ge0 .
$$
这等价于 $\Delta|u|\le\operatorname{Re}(v\Delta u)$，即所求的 Kato 不等式。

---

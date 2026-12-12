## 题面

**a)** 设 $\mathrm{T}$ 和 $\mathrm{X}$ 是两个局部紧空间，$\mathcal{C}_{+}(\mathrm{T})$ 是 $\mathrm{T}$ 上所有正连续函数组成的凸锥，而 $\mathrm{V}$ 是 $\mathcal{H}_{+}(\mathrm{T})$ 到 $\mathcal{C}_{+}(\mathrm{T})$ 中的一个映射，具有下列性质：

$$
\begin{array}{r l} \mathrm{V} (f + g) = \mathrm{V} f + \mathrm{V} g & \text {if} f, g \in \mathcal {K} _ {+} (\mathrm{X}) \\ \mathrm{V} (t f) = t (\mathrm{V} f) & \text {if} f \in \mathcal {K} _ {+} (\mathrm{X}), t \in \mathbf {R} _ {+}. \end{array}
$$

证明存在唯一的扩散 $\Lambda$ （$T$ 到 $X$ 中的扩散），使得 $\Lambda f = Vf$ （对所有 $f \in \mathcal{K}_{+}(X)$ ）。证明：若把锥 $\mathcal{C}_{+}(T)$ 换成 $T$ 上正的且局部有界的下半连续函数组成的锥，这一结果仍成立（参见习题 6）。

**b)** 设 X 的拓扑有一个可数基。证明：若把锥 $\mathcal{C}_{+}(\mathrm{T})$ 换成 T 上正的且局部有界的普遍可测函数组成的锥，上述结果仍成立。

## 解答

**(a)** 题面开头的映射定义域应为公式中所用的 \(\mathcal K_+(X)\)。对给定的 \(s\in T\)，\(g\mapsto Vg(s)\) 是此正锥上的加法及正齐次函数。因此通过
\[
 \ell_s(g-h)=Vg(s)-Vh(s),\qquad g,h\in\mathcal K_+(X),
\]
唯一延拓为 \(\mathcal K(X)\) 上的正线性泛函。若 \(g-h=g'-h'\)，加法性作用于 \(g+h'=g'+h\) 即证定义无歧义。由正线性泛函的表示定理，存在唯一正 Radon 测度 \(\lambda_s\) 实现 \(\ell_s\)。

若所有 \(Vg\) 连续，则 \(\Lambda:s\mapsto\lambda_s\) 淡连续；若它们只下半连续且局部有界，则满足第 6(a) 题的较弱条件。两种情况下，紧支撑测度下局部有界的被积函数均可积，且淡连续版或第 6(a) 题给出适宜性。因此 \(\Lambda\) 是扩散。它由 \(\mathcal K_+(X)\) 上的积分唯一确定。

**(b)** 用同一正泛函构造。在 \(X\) 有可数拓扑基时，对每个紧支撑正测度，所有 \(Vg\) 普遍可测且局部有界，故核标量本质可积。命题 2(c) 给出淡可测及适宜性，或直接用命题 9(a)。所以所得仍为唯一扩散。

---

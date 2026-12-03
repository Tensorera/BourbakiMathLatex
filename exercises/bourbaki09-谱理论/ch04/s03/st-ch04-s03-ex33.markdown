## 题面

设 $m \geqslant 1$ 是整数。

**a)** 存在唯一的线性映射 $A^{+}$ （相应地 $A^{-}$ ），它从 $\mathrm{H}^{m}(\mathbf{R})$ 到 $\mathrm{H}^{m-1}(\mathbf{R})$ ，使得

$$
\mathrm{A} ^ {+} f (x) = f ^ {\prime} (x) - x f (x) \quad (\text { resp.   A } ^ {-} f (x) = f ^ {\prime} (x) + x f (x))
$$

对所有 $f \in \mathcal{D}(\mathbf{R})$ 以及每个 $x \in \mathbf{R}$ 成立。

**b)** 映射 $A^{+}$ 是指标为 1 的弗雷德霍姆算子，而 $A^{-}$ 是指标为 -1 的弗雷德霍姆算子。（考虑埃尔米特函数在 $A^{+}$ 与 $A^{-}$ 下的像，参见 II, p. 263 的习题 3。）

## 解答

**(a)** 若 $H^m$ 是本书第 14 小节的普通 Sobolev 空间，则题面的有界延拓不存在。取非零 $\phi\in C_c^\infty(\mathbb R)$ 且 $\phi_j(x)=\phi(x-j)$。其 $H^m$ 范数恒定，但由 $x=(x-j)+j$，
$$
\|\phi_j'\mp x\phi_j\|_{H^{m-1}}
\ge j\|\phi\|_{H^{m-1}}-\|\phi'\mp x\phi\|_{H^{m-1}}\longrightarrow\infty .
$$
所以不能有与题面测试函数公式一致的连续线性映射。若“线性映射”只按代数意义理解，稠密性不保证唯一，例如可在 $H^m/C_c^\infty$ 上任取非零线性形式再乘一个固定目标向量。也不能使用同一逐点微分公式定义在整个 $H^m$ 上，例如 $(1+x^2)^{-1/2}$ 属于所有整数阶 $H^m$，但乘 $x$ 后不在 $L^2$。

**(b)** 与所给 Hermite 提示相容的版本采用谐振子尺度。设 $(h_j)_{j\ge0}$ 是标准 Hermite 正交基，定义
$$
\mathcal H^m=\left\{\sum c_jh_j:\sum_{j\ge0}(1+j)^m|c_j|^2<\infty\right\}.
$$
标准递推给出
$$
(d/dx+x)h_j=\sqrt{2j}\,h_{j-1},\qquad
(d/dx-x)h_j=-\sqrt{2(j+1)}\,h_{j+1}.
$$
两式因此定义 $\mathcal H^m\to\mathcal H^{m-1}$ 的有界单向移位。它们在测试函数上与微分表达式一致，由 Hermite 展开的递推或分部积分可见。测试函数也在此尺度中稠密：每个 $h_j$ 是 Schwartz 函数，用放大的光滑截断可在 Schwartz 拓扑中逼近它；而 Schwartz 到 $\mathcal H^m$ 的包含连续，可用谐振子 $-d^2/dx^2+x^2$ 的整数次幂控制。故在这一尺度上的连续延拓唯一。

降低算子 $d/dx+x$ 的核为 $\mathbb Ch_0$，且满射，反移位除以相应平方根即可构造有界右逆。升高算子 $d/dx-x$ 单射，其像恰为 $h_0$ 系数为零的闭超平面，反移位给出到该像的有界逆。故在修正尺度上两者都是 Fredholm 算子，而按题面 $A^\pm$ 的具体微分公式，指标应为 $\operatorname{ind}A^-=1$、$\operatorname{ind}A^+=-1$。

---

## 题面

设 X、Y 是两个豪斯多夫一致空间。对每个连续映射 $f: \mathbf{X} \to \mathbf{Y}$ ，设 $\mathbf{G}(f) \subset \mathbf{X} \times \mathbf{Y}$ 是 $f$ 的图象；$\mathbf{G}(f)$ 在 $\mathbf{X} \times \mathbf{Y}$ 中是闭的（第 I 章，§ 8，第 1 号，命题 2，推论 2）：因而 $f \to \mathbf{G}(f)$ 是 $\mathcal{C}(\mathbf{X}; \mathbf{Y})$ 到 $\mathfrak{F}(\mathbf{X} \times \mathbf{Y})$ (即 $\mathbf{X} \times \mathbf{Y}$ 的非空闭子集全体所成之集)中的一个单射映射。

a) 证明映射 $f \to \mathbf{G}(f)$ (它把 $\mathcal{C}_u(\mathbf{X};\mathbf{Y})$ 映到 $\mathfrak{F}(\mathbf{X}\times \mathbf{Y})$ 中)当 $\mathfrak{F}(\mathbf{X}\times \mathbf{Y})$ 赋有第 II 章，§ 1，习题 5 中定义的一致结构时是一致连续的。

b) 设 $\Gamma$ 是 $\mathcal{C}(\mathbf{X};\mathbf{Y})$ 在 $\mathfrak{F}(\mathbf{X}\times \mathbf{Y})$ 中 (在映射 $f\to \mathbf{G}(f)$ 下)的象，并设 $\varphi :\Gamma \to \mathcal{C}_u(\mathbf{X};\mathbf{Y})$ 是逆映射。证明若 $\mathbf{X}$ 紧，则 $\varphi$ 在 $\Gamma$ 上连续（用反证法论证）。

c) 取 X 与 Y 都为 R 的紧区间 [0, 1] 。证明 $\varphi$ 在 $\Gamma$ 上不是一致连续的。

## 解答

设 \(X\ne\varnothing\)，使所有图像非空。若 \(X=\varnothing\)，需把空图像也允许入靶空间，前两问则平凡。

**(a)** 超空间的一致伴随由乘积伴随控制：两集各自包含在另一集的相应伴随扩张中。对给定的乘积伴随，取其中的形如 \(U_X\times V_Y\) 的伴随。若所有 \(x\) 都满足 \((f(x),g(x))\in V_Y\)，则两图像中的 \((x,f(x))\)、\((x,g(x))\) 逐点相配，故两图像在要求的超空间伴随中。这证明一致连续性。

**(b)** 固定 \(f\) 与指定的 \(Y\) 伴随 \(V\)。取对称 \(W\) 使 \(W^2\subset V\)。因为 \(X\) 紧，\(f\) 一致连续，故可取 \(U\) 使 \((x,x')\in U\Rightarrow(f(x),f(x'))\in W\)。若 \(\mathbf G(g)\) 在 \(\mathbf G(f)\) 的 \(U\times W\) 扩张内，则每个 \(x\) 都有 \(x'\) 满足 \((x,x')\in U\)、\((g(x),f(x'))\in W\)，故 \((g(x),f(x))\in V\)。因此逆映射在每个 \(\mathbf G(f)\) 连续。

**(c)** 对 \(n\ge5\) 在实直线上定义 \(f_n(x)=\min(1,\max(0,n(x-1/2)))\)，令 \(g_n(x)=f_n(x-1/n)\)，并限制到 \([0,1]\)。两图像的 Hausdorff 距离至多 \(1/n\)，因为水平平移 \(1/n\) 配对同高点，在端部可用相同高度的平坦段端点配对。可是 \(f_n(1/2+1/n)=1,\ g_n(1/2+1/n)=0\)，故两函数的一致距离为 \(1\)。所以逆映射不一致连续。

---

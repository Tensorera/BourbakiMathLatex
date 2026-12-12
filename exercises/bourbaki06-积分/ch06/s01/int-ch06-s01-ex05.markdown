## 题面

\* 对每个 $t \in \mathbf{R}$，令 $\mathbf{f}(t)$ 为连续函数 $x \mapsto \exp(-2\pi itx)$，它是空间 $\mathcal{C} = \mathcal{C}_{\mathbf{C}}(\mathbf{R})$（$\mathbf{R}$ 上的连续复函数空间）中的一个元素。空间 $\mathcal{C}$ 与空间 $\mathcal{C}' = \mathcal{C}'_{\mathbf{C}}(\mathbf{R})$（$\mathbf{R}$ 上具有紧支集的复测度组成的空间）成对偶；具有紧支集的连续复函数空间 $\mathcal{K} = \mathcal{K}_{\mathbf{C}}(\mathbf{R})$ 可按典范方式与 $\mathcal{C}'$ 的一个子空间等同，办法是把函数 $\varphi \in \mathcal{K}$ 等同于关于 Lebesgue 测度以 $\varphi$ 为密度的测度。用 $\mathcal{D}$ 表示由 $\mathcal{K}$ 中具有紧支集的无穷次可微复函数所构成的子空间。试证：当 $\mathcal{C}$ 赋予拓扑 $\sigma(\mathcal{C},\mathcal{C}')$ 或拓扑 $\sigma(\mathcal{C},\mathcal{K})$ 时，$\mathbf{f}$ 关于 Lebesgue 测度 $\mu$ 不是标量可积的；然而对拓扑 $\sigma(\mathcal{C},\mathcal{D})$，$\mathbf{f}$ 是标量 $\mu$-可积的，且 $\int f d\mu$ 是测度 $\varepsilon_0$；试证在此情形命题 7 的条件得到验证。*

## 解答

对 $\sigma(\mathcal C,\mathcal C')$，以 $\varepsilon_0$ 测试即得常数 $1$，它不可积。对 $\sigma(\mathcal C,\mathcal K)$，在一致范数 Banach 空间 $C_0((-1,1))$ 上考察连续线性泛函
$$
L_R(\varphi)=\int_{-R}^R\widehat\varphi(t)\,dt
 =\int_{-1}^1\varphi(x)\frac{\sin(2\pi R x)}{\pi x}\,dx .
$$
其范数为右端核的绝对积分（用连续函数逼近核的符号）。代换 $u=2\pi R x$ 后，在各整周期中取 $|\sin u|\ge 1/2$ 的固定比例子区间，得范数至少按调和级数增长。一致有界原理给出某个 $\varphi$ 使 $\{L_R(\varphi)\}_R$ 无界；延拓为零后它属于 $\mathcal K$，而 $\widehat\varphi$ 不可积。

对 $\varphi\in\mathcal D$，分部积分给出 $\widehat\varphi$ 的快速衰减，Fourier 反演给出 $\int\widehat\varphi(t)dt=\varphi(0)$，即题称 $\varepsilon_0$。对紧 $K\subset\mathbf R$，$K$ 上总变差不超过 $1$ 的复测度构成弱星紧绝对凸集。映射
$$
m\longmapsto\left(x\mapsto\int_K e^{-2\pi itx}\,dm(t)\right)
$$
取值于 $\mathcal C$，且其 $\varphi$-测试为 $m(\widehat\varphi|_K)$，故到 $\sigma(\mathcal C,\mathcal D)$ 连续。像为包含 $f(K)$ 的紧绝对凸集，正是命题 7 所需条件。

---

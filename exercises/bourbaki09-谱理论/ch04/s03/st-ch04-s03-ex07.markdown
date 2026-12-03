## 题面

设 $n \in N$ 。我们用 $\widetilde{\gamma}$ 表示 $R^{n}$ 在从 $R^{n}$ 到 C 的函数所成空间上的线性表示，它由下式定义：

$$
\widetilde {\gamma} (h) f (x) = f (x + h)
$$

对所有 $h \in \mathbf{R}^n$ 以及每个函数 $f: \mathbf{R}^n \to \mathbf{C}$ 成立。

**a)** 对每个 $h \in R^{n}$ ，映射 $\widetilde{\gamma}(h)$ 通过向子空间的过渡定义了局部凸空间 $\mathcal{D}(\mathbf{R}^{n})$ 的一个自同构，它仍记作 $\widetilde{\gamma}(h)$ 。

**b)** 我们用 $\pmb{\gamma}$ 表示 $\mathcal{D}'(\mathbf{R}^n)$ 的与 $\widetilde{\pmb{\gamma}}(-h)$ 转置相应的自同构。若 $f \in \mathcal{D}(\mathbf{R}^n)$ ，则 $\pmb{\gamma}(h)f = \widetilde{\pmb{\gamma}}(h)f$ 对所有 $h \in \mathbf{R}^n$ 成立。

**c)** 映射 $h \mapsto \gamma(h)$ 是 $\mathbf{R}^{n}$ 在 $\mathcal{D}'(\mathbf{R}^{n})$ 中的线性表示。

$d)$ 对每个 $h \in \mathbf{R}^n$ 以及每个 $\alpha \in \mathbf{N}^n$ ，我们有 $\partial^\alpha \circ \boldsymbol{\gamma}(h) = \boldsymbol{\gamma}(h) \circ \partial^\alpha$ 。

**e)** 设 i 是满足 $1 \leqslant i \leqslant n$ 的整数，$e_{i}$ 是第 $i$ 个向量，属于 $R^{n}$ 的典范基。对每个广义函数 $f \in \mathcal{D}'(\mathbf{R}^{n})$ ，我们有

$$
\lim_{\substack{h\to 0\\ h\neq 0}}\frac{1}{h} (\boldsymbol {\gamma}(he_{i})f - f) = \partial_{i}f
$$

在赋有弱拓扑的 $\mathcal{D}'(\mathbf{R}^n)$ 中成立。

## 解答

记 $T_h\phi(x)=\phi(x+h)$。

**(a)** 对固定紧支撑 $K$ 的测试函数，$T_h$ 把支撑移到 $K-h$，并保持每阶导数的上确界。由测试函数空间的归纳极限拓扑，它连续；$T_{-h}$ 为其连续逆。

**(b)** 按定义 $\langle\gamma(h)f,\phi\rangle=\langle f,T_{-h}\phi\rangle$。若 $f$ 由测试函数给出，对积分换元 $y=x-h$，即得 $\int f(y+h)\phi(y)\,dy$，所以与 $T_h f$ 一致。

**(c)** $T_{-h}T_{-k}=T_{-(h+k)}$，代入配对给 $\gamma(h)\gamma(k)=\gamma(h+k)$，且 $\gamma(0)=I$。

**(d)** 平移与测试函数的经典导数交换。用分布导数的定义在配对内移过导数，即得 $\partial^\alpha\gamma(h)=\gamma(h)\partial^\alpha$。

**(e)** 对固定 $\phi$，$(T_{-he_i}\phi-\phi)/h\to-\partial_i\phi$ 在 $\mathcal D$ 内成立。小 $h$ 时支撑都在固定紧集上，对每阶导数用一维积分差商及其一致连续性，即知各个上确界半范数均收敛。因此
$$
\left\langle \frac{\gamma(he_i)f-f}{h},\phi\right\rangle
\longrightarrow -\langle f,\partial_i\phi\rangle
=\langle\partial_i f,\phi\rangle ,
$$
恰为弱拓扑所要求的收敛。

---

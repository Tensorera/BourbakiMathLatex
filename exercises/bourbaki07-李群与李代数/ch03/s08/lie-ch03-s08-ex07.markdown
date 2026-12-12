## 题面

**第 7 题**

设 $G$ 是实李群, H 是 G 的闭子群.$H$$G$

**(a)** 令 $\mathfrak{h}$ 为所有满足对  都有  的 $x\in \dot{\mathbf{L}} (\mathbf{G})$ 所成的集合. 则 $\exp (tx)\in \dot{\mathbf{H}}$$t\in \mathbf{R}$$\mathfrak{h}$ 是 $\mathrm{L}(\mathrm{G})$ 的李子代数. (使用 §6 的命题 8.)

**(b)** 假设 $\mathbf{H}$ 是局部紧的. 证明 $\mathbf{H}$ 是 $\mathbf{G}$ 的李子群. (首先证明 $\mathfrak{h}$ 是有限维的, 方法是证明 $\mathfrak{h}$ 中存在一个相对紧邻域. 然后仿照定理 2 的证明, 选取 $\mathrm{V}_2$, 使 $(\exp \mathrm{V}_2) \cap \mathrm{H}$ 相对紧.)

## 解答

**(a)** $\mathfrak h=\{X:\exp(tX)\in H\text{ 对所有 }t\in\mathbb R\}$ 由连续性及 $H$ 闭而为闭集，且显然对实标量稳定。对 $X,Y\in\mathfrak h$，§6 第 19 题的乘积极限（必要时先缩放）将 $\exp(t(X+Y))$ 表示为 $H$ 中元素的极限，故落在 $H$。同一题的交换子极限对正参数给 $\exp(t[X,Y])$，负参数再取逆。故 $\mathfrak h$ 对相加与括号也闭合，是李子代数。

**(b)** $H$ 局部紧，故可取一个足够小的指数坐标域，使其与 $H$ 的交相对紧，且闭包仍在一个稍大的指数坐标域。$\mathfrak h$ 的小开球均由指数送入 $H$，在稍大坐标域取对数后，因 $\mathfrak h$ 闭，可见该小球在 $\mathfrak h$ 内相对紧。局部紧的实赋范线性空间有限维，故 $\mathfrak h$ 有限维并在 $L(G)$ 中有闭补空间 $\mathfrak m$。

乘积映射 $(Y,Z)\mapsto\exp Y\exp Z$（$Y\in\mathfrak h,Z\in\mathfrak m$）在单位附近给解析坐标，因导数为直接和同构。若在任意小的这类邻域中都有 $H$ 的点不在 $\exp\mathfrak h$ 局部片，除去它的 $\exp Y\in H$ 因子，得到非零 $Z_j\in\mathfrak m$、$Z_j\to0$、$\exp Z_j\in H$。选正整数 $m_j$ 使 $m_j\|Z_j\|$ 落在某个固定的小环带 $[a,2a]$ 内，并使这环带在前述相对紧的指数域中。$\exp(m_j Z_j)\in H$，故取子列使 $m_j Z_j$ 收敛到非零 $Z\in\mathfrak m$。任给 $t\in\mathbb R$，选整数 $k_j$ 使 $k_j/m_j\to t$，则 $k_j Z_j\to tZ$。由 $H$ 闭及各整数幂都在 $H$，得 $\exp(tZ)\in H$。因此 $Z\in\mathfrak h$，与补空间性质矛盾。

故 $H$ 在单位附近恰是 $\mathfrak h$ 的指数子流形片。平移给出所有点的同样结论，故 $H$ 为李子群。

---

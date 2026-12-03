## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

称一个拓扑群为单生的，如果存在群中的一个元素，它的幂在群中稠密；称它为螺线管群，如果存在从 R 到该群中的连续同态，其像是稠密的。

**a)** 沿用练习 9 的记号，群 $\Delta_{\pmb{a}}$ 是单生的。

**b)** 每个紧的单生全不连通群都拓扑同构于形如 $\Delta_{a}$ 的群。

**c)** 设 G 是紧的。为使 G 是单生的，必要且充分的是 $\widehat{G}$ 同构于赋予离散拓扑的 T 的一个子群。

**d)** 设 G 是紧的。下列条件等价：

**(i)** G 是螺线管群；

**(ii)** $\widehat{\mathbf{G}}$ 同构于赋予离散拓扑的 $\mathbf{R}$ 的一个子群；

**(iii)** $\widehat{\mathbf{G}}$ 是无挠的，且 $\operatorname{Card}(\widehat{\mathbf{G}}) \leqslant \mathfrak{c}$（连续统的基数）；

**(iv)** G 是 $(\Sigma_{\boldsymbol{a}})^{\mathfrak{c}}$ 的一个商，其中 $\boldsymbol{a}=(n+2)_{n\geqslant0}$。

**e)** 若 G 是紧的螺线管群，则 G 是单生的。

## 解答

**a)** $\Delta_{\boldsymbol a}$ 中 $1$ 的整数倍构成稠密的 $\mathbf Z$ 的像。

**b)** 对紧、单生且全不连通的交换群 $K$，令 $x$ 为其拓扑生成元。任一开子群 $U$ 给出由 $x+U$ 生成的有限循环商 $K/U$。对于每个整数 $m\ge1$，至多有一个指数 $m$ 的开子群，因为相应的商映射可由 $x\mapsto1$ 规范化，在稠密的 $\mathbf Zx$ 上已经唯一。开子群构成单位元邻域基，从而此基至多可数。若 $K$ 无限，选取严格递减的开子群序列 $U_n$ 作为一组单位元邻域基。令 $m_n=[K:U_n]$，取 $a_0=m_0>1$、$a_n=m_n/m_{n-1}>1$。用 $x$ 识别各有限商后，紧性与分离性给出 $K\simeq\varprojlim\mathbf Z/m_n\mathbf Z=\Delta_{\boldsymbol a}$。严格按练习 9 的定义，题面漏除了有限群。有限的 $K$ 是有限循环群，可用有限的逆极限序列表示，任何题设中的无限序列 $\boldsymbol a$ 都给出无限群。

**c)** 设 $\Gamma=\widehat G$。$x\in G$ 的幂稠密，恰当且仅当 $\chi(x)=1$ 蕴含 $\chi=1$，因为闭子群由零化子决定。这等价于求值同态 $\Gamma\to T$ 单射。反过来，任一此种单射，按 $\Gamma$ 上的离散拓扑视作一个酉特征标，由双对偶定理给出一个 $x\in G$。

**d)** 取对偶把 $\mathbf R\to G$ 的连续稠密像同态对应到 $\Gamma\to\mathbf R$ 的单射，因此 (i) 与 (ii) 等价。(ii) 蕴含 (iii)。若 (iii) 成立，则 $\Gamma$ 嵌入 $\Gamma\otimes_{\mathbf Z}\mathbf Q$，后者的维数至多 $\mathfrak c$，故存在到 $\mathbf R$ 的 $\mathbf Q$ 线性嵌入。这给出 (ii)。另一方面，由练习 9 e)，$(\Sigma_{\boldsymbol a}^{\mathfrak c})^\wedge\simeq\mathbf Q^{(\mathfrak c)}$。任意满足 (iii) 的 $\Gamma$ 都嵌入这个群，因为其有理化的维数至多 $\mathfrak c$。反之其任一子群均满足 (iii)。按对偶的子群与商对应，(iii) 与 (iv) 等价。

**e)** 若 $u:\mathbf R\to G$ 像稠密，按 (ii) 将 $\Gamma$ 视为 $\mathbf R$ 的子群。为证明单生性，不能只把某个 $u(t)$ 固定为候选，因为当 $\Gamma=\mathbf R_d$ 时所有这些点都失败。改取从 $\mathbf R$ 到与 $\mathbf Q$ 交为零的一个 $\mathbf Q$ 线性子空间 $V\subset\mathbf R$ 的 $\mathbf Q$ 线性同构。例如可在含 $1$ 的有理基中删去 $1$，所得其余基向量仍有势 $\mathfrak c$。复合 $\Gamma\hookrightarrow\mathbf R\simeq V\to\mathbf R/\mathbf Z$ 是单射。由 c)，$G$ 单生。

---

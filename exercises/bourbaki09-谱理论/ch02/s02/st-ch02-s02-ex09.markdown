## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

**a)** 设 $\boldsymbol{a}=(a_{n})_{n\geqslant0}$ 是一个整数序列，均 > 1。我们给 Z 赋予如下的拓扑环结构：其中子集 $Za_{0}a_{1}\cdots a_{n}$（$n\geqslant0$）构成 0 的一个基本邻域系。我们用 $\Delta_{a}$ 表示这个环的完备化。它是紧的、可度量的、全不连通的。若 p 是素数且对所有 i 有 $a_{i}=p$，则我们有 $\Delta_{a}=Z_{p}$。

**b)** 我们用 $\mathbf{Z}(\boldsymbol{a}^{\infty})$ 表示形如 $\exp(2i\pi l/(a_{0}a_{1}\cdots a_{r}))$（其中 $l \in Z$ 且 $r \in N$）的复数所成的乘法群，并赋予离散拓扑。则 $\chi \mapsto \chi(1)$ 是从 $\widehat{\Delta}_{\boldsymbol{a}}$ 到 $\mathbf{Z}(\boldsymbol{a}^{\infty})$ 上的同构。

**c)** 设 B 为 $\mathbf{R} \times \Delta_{\boldsymbol{a}}$ 的由 $(n, n)$（$n \in \mathbf{Z}$）组成的子群；它是离散的。我们置 $\Sigma_{\boldsymbol{a}} = (\mathbf{R} \times \Delta_{\boldsymbol{a}})/\mathrm{B}$。它是一个紧的、可度量的连通群。（注意 $\mathbf{R}$ 在 $\Sigma_{\boldsymbol{a}}$ 中的典范像是稠密的，并利用 II，第 244 页，引理 1。）

$d)$ 设 $\Gamma_{\boldsymbol{a}}$ 为离散群 $\mathbf{Q}$ 的由形如 $l/(a_{0}a_{1}\cdots a_{r})$（其中 $l\in\mathbf{Z}$ 且 $r\in\mathbf{N}$）的有理数组成的加法子群。若 $\chi\in\widehat{\Sigma}_{\boldsymbol{a}}$，则 $\chi$ 定义了 $\mathbf{R}\times\Delta_{\boldsymbol{a}}$ 的一个酉特征标，从而定义了 $\mathbf{R}$ 的一个形如 $x\mapsto\exp(2i\pi\alpha_{\chi}x)$ 的酉特征标（其中 $\alpha_{\chi}\in\mathbf{R}$）。则 $\chi\mapsto\alpha_{\chi}$ 是从 $\widehat{\Sigma}_{\boldsymbol{a}}$ 到 $\Gamma_{\boldsymbol{a}}$ 上的同构。

**e)** 证明 $\widehat{\mathbf{Q}}$ 典范地同构于 $\Sigma_{\pmb{a}}$，其中序列 $\pmb{a}$ 由 $a_{n} = n + 2$（对所有 $n \geqslant 0$）定义。

**f)** 设 $R_{d}$ 为赋予离散拓扑的群 R。证明 $\widehat{R}_{d}$ 同构于 $(\widehat{\Sigma}_{\boldsymbol{a}})^{\mathfrak{c}}$，其中 $a_{n}=n+2$，c 是连续统的基数。（考察 R 作为 Q-向量空间的一组基。）

## 解答

记 $m_r=a_0a_1\cdots a_r$。

**a)** 典范映射 $\mathbf Z\to\varprojlim_r\mathbf Z/m_r\mathbf Z$ 是单射，诱导题中的拓扑，且像稠密，因为每个有限阶段的兼容余数都可由一个整数代表。逆极限是有限离散环乘积的闭子环，因而紧、可度量且全不连通。它完备，故就是 $\Delta_{\boldsymbol a}$。当 $m_r=p^{r+1}$ 时，这是 $\mathbf Z_p$ 的定义。

**b)** 一个连续特征标在某个开子群 $m_r\Delta_{\boldsymbol a}$ 上平凡。这是因为在圆群中可取不含任何非平凡子群的单位元小弧，而此弧的原像包含一个开子群。所用开子群也可写作投影到 $\mathbf Z/m_r\mathbf Z$ 的核，两者相等，因为乘 $m_r$ 的紧像包含 $m_r\mathbf Z$，后者在该核中稠密。因此每个特征标来自某个 $\mathbf Z/m_r\mathbf Z$，其在 $1$ 处取值为一个 $m_r$ 次单位根。每个这样的根都给出一个特征标。又因 $\mathbf Z$ 稠密，求值映射单射。两边皆离散，得到拓扑同构。

**c)** 子群 $B$ 随第一坐标取整数，故是闭离散的。每个陪集可选第一坐标属于 $[0,1]$ 的代表，所以商是紧的。原群有可数基，商映射开，故商亦有可数基并可度量。对 $n\in\mathbf Z$，$(0,n)$ 与 $(-n,0)$ 在商中同类。$\mathbf Z$ 在 $\Delta_{\boldsymbol a}$ 中稠密，故 $\mathbf R\times\{0\}$ 的像稠密。该像连通，其闭包也连通。

**d)** 原群的特征标形如 $(x,z)\mapsto e^{2\pi i\alpha x}\eta(z)$，并且在 $B$ 上平凡恰当且仅当 $\eta(1)=e^{-2\pi i\alpha}$。由 b)，给定 $\alpha$，这种 $\eta$ 存在且唯一，当且仅当 $\alpha\in\bigcup_r m_r^{-1}\mathbf Z=\Gamma_{\boldsymbol a}$。这给出所求同构，两边均离散。

**e)** 若 $a_n=n+2$，则 $m_r=(r+2)!$，故 $\Gamma_{\boldsymbol a}=\mathbf Q$。对 d) 的典范同构取对偶并使用双对偶定理，即得 $\widehat{\mathbf Q}\simeq\Sigma_{\boldsymbol a}$。

**f)** 题面及法文原版 II.306 页中右端的对偶帽应去掉。取 $\mathbf R$ 的一组 $\mathbf Q$ 基 $I$。它有势 $\mathfrak c$，因为无限维有理向量空间的势为 $\max(|I|,\aleph_0)$，且 $\mathbf R$ 不可数。因而 $\mathbf R_d\simeq\bigoplus_I\mathbf Q$，取对偶并使用 e)，得到 $\widehat{\mathbf R_d}\simeq\prod_I\Sigma_{\boldsymbol a}=\Sigma_{\boldsymbol a}^{\mathfrak c}$。若右端保留帽号，则为离散群 $\mathbf Q$ 的乘积，它既不紧也不连通，而左端为紧连通群。

---

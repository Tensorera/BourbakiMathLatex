## 题面

**第 4 题**

选取一个分离的正二次型 $\mathbf{Q}$（$\mathfrak{g}$ 上的，在 $\operatorname{Ad}(\mathbf{G})$ 下不变）。对 $x \in \mathfrak{t}$，置 $\vartheta_0(x) = \sum_{u \in \Gamma(\mathbf{T})} e^{-\mathbf{Q}(x + u)}$。

**a)** 证明 $\vartheta_0$ 是一个 $C^\infty$ 类函数（在 $\mathfrak{t}$ 上），且存在函数 $\vartheta_1$（$C^\infty$ 类的，在 $T$ 上）使 $\vartheta_1 \circ \exp_T = \vartheta_0$。

**b)** 证明存在唯一的中心函数 $\vartheta$（$\mathbf{G}$ 上的，$\mathrm{C}^{\infty}$ 类），它在 $\mathrm{T}$ 上的限制等于 $\vartheta_{1}$。对每个极大环面 $\mathrm{S}$（$\mathrm{G}$ 的）与所有 $x\in \mathrm{L}(\mathrm{S})$，我们有

$$
\vartheta (\exp x) = \sum_ {u \in \Gamma (S)} e ^ {- Q (x + u)}.
$$

**c)** 设 A 是 t 的一个单房，dx 是 t 上的一个 Haar 测度，h 是 t 上在仿射 Weyl 群 $W_{a}^{\prime}$ 下不变的局部可积函数（§5，节 2）。证明等式

$$
\int_ {\mathrm{A}} h (x) d x = \frac {1}{w (\mathrm{G})} \int_ {\mathfrak {t}} h (x) e ^ {- \mathrm{Q} (x)} (\vartheta_ {0} (x)) ^ {- 1} d x.
$$

$d$ ) 对 $x\in \mathfrak{g}$，置 $\xi (x) = \lambda_{\mathfrak{g}}(x)e^{-\mathrm{Q}(x)}(\vartheta (\exp x))^{-1}$，其中 $\lambda_{\mathfrak{g}}(x) = \det \frac{e^{\operatorname*{ad}x} - 1}{\operatorname*{ad}x}$（§6，节 3）。证明 $\xi$ 是一个 $\mathrm{C}^\infty$ 类函数（$\mathfrak{g}$ 上的），且若 $\mu$ 是 $\mathfrak{g}$ 上的一个 Haar 测度，则 $\exp_{\mathrm{G}}$ 下测度 $\xi \mu$ 的像是 G 上的一个 Haar 测度（利用 $c$ ) 以及定理 1 的推论 2 与命题 4（§6，节 2 与节 3））。

**e)** 证明公式 $\vartheta_0(x) = m\sum_{\lambda \in \mathrm{X(T)}}\exp (\delta (\lambda)(x) - \frac{1}{4}\mathbf{Q}'(\delta (\lambda)))$（对 $x\in \mathfrak{t}$），其中 $\mathbf{Q}'$ 是 $\mathfrak{t}_{\mathbf{C}}^{*}$ 上的二次型，它是 $\mathfrak{t}_{\mathbf{C}}$ 上由 $\mathbf{Q}$ 诱导的二次型的逆型，$m$ 是一个应当算出的常数（利用 Poisson 公式，参见~《谱理论》（编纂中）第 II 章，§1，节 8）。推出等式 $\vartheta (t) = m\sum_{\lambda \in \mathrm{X(T)}}e^{-\mathrm{Q}'(\delta (\lambda)) / 4}t^{\lambda}$（对 $t\in \mathrm{T}$）。

## 解答

**a)** 对 $x$ 在固定紧集内，任意阶导数的各项由关于 $u$ 的多项式乘一致高斯衰减所控制，格点和绝对一致收敛。故可逐项求导，且平移任一格向量只重排和，得到光滑下降。

**b)** $W$ 保持格与型，所以 $\vartheta_1$ 是 $W$-不变光滑函数。由 §8 第 3 段的中心函数限制定理，它唯一延到光滑中心函数；也可先按共轭类连续延拓，再用 Weyl 积分和分母把各角色系数写成环面光滑函数的 Fourier 系数，得快速下降，继而知光滑。任一 $S$ 与 $T$ 共轭，且共轭同时保指数、格和 $Q$，故给所求展开。

**c)** 先取格 $\Lambda=\Gamma(T)$ 的基本域 $F$。由于 $h,\vartheta_0$ 格周期，在全空间上逐格平移求和得
$$
\int_{\mathfrak t} h(x)e^{-Q(x)}/\vartheta_0(x)\,dx
=\int_F h(x)\,dx .
$$
此步骤对局部可积的周期函数也成立，因为绝对值的同一等式保证绝对可积。因此若 $A$ 取为 $W\ltimes\Lambda$ 的可测基本域，标准有限 Weyl 群计数给题式。按 §5 所定义的真正单房是 $W\ltimes N(G,T)$ 的基本域；在紧半单情形，对周期函数的积分应为右边乘 $[\Lambda:N(G,T)]$，因前者是后者的有限指标子群。例如非单连通的 $SO(3)$ 该因子为二。单连通时因子一；若有正维中心，单房在中心方向无界，须在该方向也取格域才可使用题式。

**d)** 指数 Jacobian 是光滑函数，且 $\vartheta$ 处处正。对测试函数先沿共轭平均，再用 Lie 代数的 Weyl 积分公式。Cartan 上的 Jacobian 与该公式的判别式相乘为
$$
\det(\operatorname{ad}x|_{\mathfrak g/\mathfrak t})\lambda_{\mathfrak g}(x)
=\prod_{\alpha>0}|1-e^{\delta(\alpha)(x)}|^2.
$$
这是在每对根空间将分母 $\delta(\alpha)(x)$ 约去。此乘积及测试函数的指数拉回都是格周期，于是用 c) 的格域恒等式，消去 $e^{-Q}/\vartheta_0$ 对格域积分的影响。剩下恰为群上的 Weyl 积分公式，至多差由原 Haar 归一决定的正常数。Jacobian 本身是非负的且在 Cartan 上不超过一，因为各根对贡献 $\big|\frac{e^{is}-1}{s}\big|^2$；和高斯相乘也给全空间可积。

**e)** 令 $\ell_\lambda=\delta(\lambda)/i$ 为实线性形式。用 $Q$ 的欧氏体积，并写 $v_Q=\operatorname{covol}_Q\Lambda$，在周期化高斯的 Fourier 系数中展开格和并换元，得到
$$
\frac1{v_Q}\int_{\mathfrak t}e^{-Q(x)}e^{-i\ell_\lambda(x)}\,dx
=\frac{\pi^{\dim\mathfrak t/2}}{v_Q}
  e^{-Q_{\mathbb R}^*(\ell_\lambda)/4}.
$$
这是各正交坐标的一维高斯 Fourier 公式，所以 $m=\pi^{\dim\mathfrak t/2}/v_Q$。按题指定的复双线性逆型，$Q'(\delta(\lambda))=-Q_{\mathbb R}^*(\ell_\lambda)$。故指数应为 $\delta(\lambda)(x)+Q'(\delta(\lambda))/4$，在环面上应为 $e^{Q'(\delta(\lambda))/4}t^\lambda$；原负号会造成非零格方向的系数增长。修正后的系数高斯衰减，两式均绝对收敛。

---

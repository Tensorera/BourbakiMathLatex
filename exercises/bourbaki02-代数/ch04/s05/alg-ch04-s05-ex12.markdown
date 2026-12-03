## 题面

设 $k$ 是一个交换环， $E$ 为 $k$ -模， $B$ 为 $k$ -代数（不一定是结合的）。设 $\Delta$ 为 $\Gamma(E)$ 的余积（参见练习 3）。对任意级数 $\sigma, \sigma' \in S(E, B)$，我们用 $\sigma \cdot \sigma'$ 表示级数 $m \circ (\sigma \otimes \sigma') \circ \Delta$，其中 $m$ 表示 $B \otimes_k B$ 到 $B$ 中的、由 $B$ 中乘法定义的线性映射。

a) 证明映射 $(\sigma, \sigma') \mapsto \sigma \cdot \sigma'$ 在 S(E, B) 上定义了一个 $k$ -代数结构（参见练习 11）。证明若 B 是结合的（相应地，交换的、含单位元的），则 S(E, B) 是结合的（相应地，交换的、含单位元的）（参见 III，第 578-584 页）。

b) 假设 B 是结合的且含单位元。证明 S(E, B) 中的可逆元素是那些使 σ(1) 在 B 中可逆的级数 σ。

c) 假设 E 是一个自由 $k$ -模，并且 $(e_i)_{i \in I}$ 是 E 的一组基。对每个 $\alpha \in \mathbf{N}^{(I)}$，令 $e^{(\alpha)} = \Pi \gamma_{\alpha(i)}(e_i)$，并用 $f^\alpha$ 表示 E 上取值于 $k$ 的、由 $f^\alpha(e^{(\beta)}) = \delta_{\alpha, \beta}$（对每个 $\beta \in \mathbf{N}^{(I)}$，克罗内克指标）定义的级数（参见练习 8）。证明 $f^\alpha f^\beta = f^{\alpha + \beta}$ 对任意 $\alpha, \beta \in \mathbf{N}^{(I)}$ 成立。由此推出，当 I 有限时，代数 $S(E, k)$ 同构于形式幂级数代数 $k[[(X_i)_{i \in I}]$ 。

## 解答

**(a)** $\Delta$、张量和 $m$ 均为线性，从而卷积在两个变量上双线性，给出 $k$-代数结构。若 $B$ 的乘法结合，计算三重卷积时，两种次序分别用 $(\Delta\otimes1)\Delta$ 与 $(1\otimes\Delta)\Delta$，先将三个输出交给 $\sigma,\tau,\rho$，再在 $B$ 中相乘。余结合性和 $B$ 的结合性使结果相同。若 $B$ 交换，则余交换性使两个卷积因子可交换。若 $B$ 有单位，令 $\mathbf 1:\Gamma(E)\to B$ 为 $x\mapsto\varepsilon(x)1_B$，由余单位恒等式，$\mathbf 1$ 是双侧卷积单位。

**(b)** 因 $\Delta(1)=1\otimes1$，评价 $\sigma\mapsto\sigma(1)$ 是含幺代数同态。所以可逆级数的常数值必可逆。反过来，对任意 $b\in B$，令 $\overline b(x)=\varepsilon(x)b$。由余单位关系，$\overline b$ 左乘或右乘级数，等于对其取值在 $B$ 中左乘或右乘 $b$。若 $b=\sigma(1)$ 可逆，写 $\sigma=\overline b(\mathbf 1-z)$，其中 $z(1)=0$。$\Delta$ 保持总次数，故阶为 $\geqslant a$ 与阶为 $\geqslant b$ 的级数的乘积阶至少为 $a+b$。特别地 $z^j$ 消去所有次数 $<j$ 的部分。于是 $\sum_{j\geqslant0}z^j$ 在每个输入上是有限和，定义一个级数。由有限几何恒等式，此和是 $\mathbf 1-z$ 的双侧卷积逆。再乘以常数级数的逆，即得 $\sigma$ 的逆。

**(c)** 余积在第 8 题的基上满足

$$
\Delta(e^{(\gamma)})=\sum_{\alpha+\beta=\gamma}e^{(\alpha)}\otimes e^{(\beta)},
$$

因为在每个基字母的分幂上分别用第 3 题的公式，再相乘。应用 $f^\alpha,f^\beta$ 于两个因子，恰在 $\gamma=\alpha+\beta$ 时得到 $1$，否则为零。因此 $f^\alpha f^\beta=f^{\alpha+\beta}$。若 $I$ 有限，则任意级数对应于系数族 $(\sigma(e^{(\alpha)}))_\alpha$，即形式幂级数 $\sum_\alpha\sigma(e^{(\alpha)})X^\alpha$。上式表明卷积恰为系数卷积，故这是到 $k[[(X_i)_{i\in I}]]$ 的代数同构。

---

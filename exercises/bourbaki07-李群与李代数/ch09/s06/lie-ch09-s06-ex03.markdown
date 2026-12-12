## 题面

**第 3 题**

设 $\mu$ 是加法群 $\mathfrak{g}$ 上的一个 Haar 测度。

**a)** G 上存在唯一的具有下列性质的 Haar 测度 $\mu_{G}$：若 $\omega_{G}$ 与 $\omega_{g}$ 分别是 G 与 g 上次数为 n 的不变微分形式，满足 $\omega_{\mathrm{G}}(e)=\omega_{\mathfrak{g}}(0)$ 且 $|\omega_{g}|=\mu$，则 $|\omega_{G}|=\mu_{G}$。映射 $\mu\mapsto\mu_{G}$ 是从 g 上 Haar 测度的集合到 G 上相应的集合的一个双射。

**b)** 选取一个在 g 下不变的内积 ( | )，以及 t 上的一个 Haar 测度 $\tau$，使得 $\mu$（相应地 $\tau$）当 g（相应地 t）借助一个标准正交基与 $R^{n}$（相应地与 $R^{r}$）等同起来时对应于 Lebesgue 测度。证明公式

$$
\int_ {t} \pi_ {\mathfrak {g}} (x) e ^ {- (x | x) / 2} d \tau (x) = (2 \pi) ^ {n / 2} \frac {\tau_ {\mathrm{T}} (\mathrm{T})}{\mu_ {\mathrm{G}} (\mathrm{G})} w (\mathrm{G}).
$$

**c)** 把 X(T) 与希尔伯特空间 $t^{*}$ 的一个子集借助映射 $(2\pi i)^{-1}\delta$（§4，节 2）等同起来，并置 $\mathrm{P}(x)=\prod_{\alpha\in\mathrm{R}_{+}}\langle\alpha,x\rangle$（对 $x\in t$）。用习题 1 与 2 的记号，证明

$$
\frac {\tau_ {\mathrm{T}} (\mathrm{T})}{\mu_ {\mathrm{G}} (\mathrm{G})} = (2 \pi) ^ {\mathrm{N}} w (\mathrm{G}) ^ {- 1} (\mathrm{P} | \mathrm{P}) = \pi^ {\mathrm{N}} \prod_ {\alpha \in \mathrm{R} _ {+}} (\alpha | \alpha) \prod_ {i = 1} ^ {l} m _ {i}!
$$

$d$ ) 用 §3 习题 9 的记号，设 $\mathfrak{g}_{\mathbf{Z}}$ 是 $\mathfrak{g}$ 中由 $(2\pi)^{-1}\Gamma (\mathrm{T})$ 与诸元素 $u_{\alpha},v_{\alpha}$（$\alpha \in \mathbb{R}$）生成的 Z-李子代数。证明等式

$$
\mu_ {\mathrm{G}} (\mathrm{G}) = \mu (\mathfrak {g} / \mathfrak {g} _ {\mathbf {Z}}) \frac {2 ^ {r} \pi^ {\mathrm{N} + r}}{\prod_ {i} m _ {i} !}.
$$

**e)** 假定 G 是单连通的。证明 l = r，且

$$
\mu_ {\mathrm{G}} (\mathrm{G}) = 2 ^ {l / 2} \pi^ {- \mathrm{N}} f ^ {1 / 2} \prod_ {\alpha \in \mathrm{R} _ {+}} (\alpha | \alpha) ^ {- 1} \prod_ {i = 1} ^ {l} (\alpha_ {i} | \alpha_ {i}) ^ {- 1 / 2} \prod_ {i} (m _ {i}!) ^ {- 1},
$$

其中 $\{\alpha_1, \ldots, \alpha_l\}$ 是 $R$ 的一个基，$f$ 是 $R$ 的连通指数。

$f$ ) 再假定 $\mathbb{R}$ 不可约且其所有根都等长；取 $\mathfrak{g}$ 上的内积为 Killing 型的相反数。证明 $\mu_{\mathrm{G}}(\mathrm{G}) = (2\pi)^{\mathrm{N} + r}(2h)^{n / 2}f^{1 / 2}\prod_{i}(m_i!)^{-1}$。

## 解答

**a)** 从单位元处的密度出发，用左平移得到唯一左不变光滑密度。紧群是幺模的，这一密度也右不变，定义其 Haar 测度。任一 Haar 测度是这种测度的唯一正倍数，故在 $\mathfrak g$ 与 $G$ 的两组 Haar 测度间得到题列双射。

**b)** 对 $\mathfrak g$ 使用 Weyl 积分公式。在由内积诱导的商密度下，共轭映射 $G/T\times\mathfrak t_r\to\mathfrak g_r$ 以 $w(G)$ 为覆叠次数，根平面方向的 Jacobian 是 $\pi_{\mathfrak g}(x)$。若使用在 $G,T$ 上分别由内积确定的密度，商密度总质量为 $\mu_G(G)/\tau_T(T)$。应用换元于不变函数 $e^{-\|x\|^2/2}$，并用 $\mathfrak g$ 中的积分为 $(2\pi)^{n/2}$，就得到
$$
\int_{\mathfrak t}\pi_{\mathfrak g}(x)e^{-\|x\|^2/2}\,d\tau(x)
=(2\pi)^{n/2}\frac{\tau_T(T)}{\mu_G(G)}w(G).
$$

**c)** 按所给根的归一化，
$\pi_{\mathfrak g}(x)=\prod_{\alpha>0}(-d\alpha(x)^2)=(2\pi)^{2N}P(x)^2$。
习题 2 e) 给出 $\Delta P=0$，习题 2 d) 给出
$\int_{\mathfrak t}P(x)^2e^{-\|x\|^2/2}\,d\tau=(2\pi)^{r/2}(P|P)$。
以此代入 b)，用 $n=r+2N$，得比例 $(2\pi)^N w(G)^{-1}(P|P)$，再代入习题 1 c) 即为另一个表达式。

**d)** 设 $\Gamma=\Gamma(T)$，则 $\tau_T(T)=\tau(\mathfrak t/\Gamma)$。§3 习题 9 c) 的正交根平面余体积公式给出
$$
\mu(\mathfrak g/\mathfrak g_{\mathbb Z})=(2\pi)^{-r}\tau_T(T)
\prod_{\alpha>0}\|iH_\alpha\|^2 .
$$
在此根归一化下，$K_\alpha=2\pi iH_\alpha$ 是根 $\alpha$ 的欧氏结点，故 $\|iH_\alpha\|^2=\pi^{-2}(\alpha|\alpha)^{-1}$。将此式与 c) 合用，消去 $\tau_T(T)$ 和根长度积，得到所列 $2^r\pi^{N+r}/\prod_i m_i!$ 因子。

**e)** 紧且单连通的 $G$ 半单，故 $r=l$，而 $\Gamma$ 以 $K_{\alpha_i}=2\alpha_i^\sharp/(\alpha_i|\alpha_i)$ 为格基。设 $B$ 是根基的 Gram 矩阵，$D=\operatorname{diag}((\alpha_i|\alpha_i))$。Cartan 矩阵为 $2BD^{-1}$，其行列式为 $f$，所以
$$
\tau_T(T)^2=\det(4D^{-1}BD^{-1})=2^l f\prod_i(\alpha_i|\alpha_i)^{-1}.
$$
取平方根并代入 c)，即得题式。

**f)** 对 $x\in\mathfrak t$，负 Killing 型给出
$\|x\|^2=(2\pi)^2\sum_{\alpha\in R}\langle\alpha,x\rangle^2$。
在正交基上取迹，利用 $|R|=rh$ 以及等长性，得共同的根长度平方 $(2\pi)^{-2}h^{-1}$。e) 中根长度的总幂为 $-(N+r/2)=-n/2$（以长度平方计）。代入得
$$
\mu_G(G)=(2\pi)^{N+r}(2h)^{n/2}f^{1/2}\prod_i(m_i!)^{-1}.
$$

---

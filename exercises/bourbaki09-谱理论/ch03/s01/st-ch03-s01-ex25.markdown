## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

**a)** 设 $N \geqslant 1$ 是一个整数。我们用 $G_{N}$（相应地，$H_{N}$）表示集合 $\{-1,1\}^{N}$（相应地，集合 $\{-1,2\}^{N}$）。我们用 $\mu_{N}$（相应地，$\nu_{N}$）表示 $G_{N}$ 上（相应地，$H_{N}$ 上）总质量为 1 的正测度，使得对每个 $(t_{i})_{1 \leqslant i \leqslant N}$（属于 $G_{N}$，相应地，属于 $H_{N}$），有 $\mu_{\mathrm{N}}((t_{i})_{1 \leqslant i \leqslant N}) = \frac{1}{2^{\mathrm{N}}}$ ，相应地，

$$
\nu_ {\mathrm{N}} ((t _ {i}) _ {1 \leqslant i \leqslant \mathrm{N}}) = \left(\frac {1}{3}\right) ^ {j} \left(\frac {2}{3}\right) ^ {\mathrm{N} - j},
$$

其中 j 是使得 $t_{i}=2$ 的指标 i 的个数。

存在一个实数 $c > 0$，使得对每个由复数组成的族 $(a_{i})_{1\leqslant i\leqslant N}$，我们有

$$
\mu_ {\mathrm{N}} \Big (\Big \{(t _ {i}) _ {1 \leqslant i \leqslant \mathrm{N}} \in \mathrm{G} _ {\mathrm{N}} | \Big | \sum_ {i = 1} ^ {\mathrm{N}} a _ {i} t _ {i} \Big | > c (\log \mathrm{N}) ^ {1 / 2} \Big (\sum_ {i = 1} ^ {\mathrm{N}} | a _ {i} | ^ {2} \Big) ^ {1 / 2} \Big \} \Big) <   \frac {c}{\mathrm{N} ^ {3}},
$$

以及

$$
\nu_ {\mathrm{N}} \Big (\Big \{(t _ {i}) _ {1 \leqslant i \leqslant \mathrm{N}} \in \mathrm{H} _ {\mathrm{N}} | \left| \sum_ {i = 1} ^ {\mathrm{N}} a _ {i} t _ {i} \right| > c (\log \mathrm{N}) ^ {1 / 2} \Big (\sum_ {i = 1} ^ {\mathrm{N}} | a _ {i} | ^ {2} \Big) ^ {1 / 2} \Big \} \Big) <   \frac {c}{\mathrm{N} ^ {3}}.
$$

（我们可以假设 $a_{i} \in \mathbf{R}$ 对所有 $i$ 成立，且 $\sum |a_{i}|^{2} = 1$ 。对第一个不等式，证明并利用上界估计

$$
\int_ {G _ {N}} \exp \left(\lambda \left| \sum_ {i = 1} ^ {N} a _ {i} t _ {i} \right|\right) d \mu_ {N} \leqslant 2 \exp (\lambda^ {2})
$$

对每个实数 $\lambda > 0$ 成立；对第二个上界估计，利用不等式 $\frac{1}{3}(e^{2x} + 2e^{-x}) \leqslant e^{2x^2}$（对所有 $x \in \mathbf{R}$）以类似的方式推理。）

**b)** 对 $k \in N$，令 $\mathrm{A}_{k} = \mathbf{Z}/(3 \cdot 2^{k})\mathbf{Z}$ 。存在一个不依赖于 k 的实数 $c' > 0$，以及一个函数 $f_{k} \colon \widehat{\mathrm{A}}_{k} \to \{-1, 2\}$，使得

$$
\sum_ {\chi \in \widehat {\mathrm{A}} _ {k}} f _ {k} (\chi) = 0
$$

且对所有 $x \in A_{k}$ ，有

$$
\Big | \sum_ {\chi \in \widehat {\mathrm{A}} _ {k}} \chi (x) f _ {k} (\chi) \Big | \leqslant c ^ {\prime} (k + 1) ^ {1 / 2} 2 ^ {k / 2}.
$$

（利用 $a$），确定满足第二个条件的函数 $f_{k}$ 的存在性，然后修改 $f_{k}$ 以得到第一个条件。）

我们用 $B_{k}$（相应地，$C_{k}$）表示特征标 $\chi$（$A_{k}$ 上的）中满足 $f_{k}(\chi)=2$（相应地，$f_{k}(\chi)=-1$）者所成的集合。我们有 $\mathrm{Card(B_{k})}=2^{k}$ 和 $\mathrm{Card(C_{k})}=2^{k+1}$ 。

对每个 $k \geqslant 1$ ，我们固定一个双射 $\iota_k \colon B_k \to C_{k-1}$ 。

我们用 A 表示诸 $A_{k}$（$k \in N$）的不交并；我们赋给 A 离散拓扑，并记 $\mathrm{E} = \mathcal{C}_{b}(\mathrm{A})$ 。

我们固定一个函数族 $\varepsilon = (\varepsilon_k)_{k\geqslant \mathbf{N}}$，其中的函数 $\varepsilon_{k}\colon \mathrm{B}_{k}\to \{-1,1\}$。然后我们定义函数 $e_{k,\chi}\in \mathrm{E}$（对 $k\in \mathbf{N}$ 和 $\chi \in \mathrm{B}_k$）如下：

$$
e _ {k, \chi} (x) = \left\{ \begin{array}{l l} \iota_ {k} (\chi) (x) & \text { if } k \geqslant 1 \text {   and   } x \in \mathrm{A} _ {k - 1}, \\ \varepsilon_ {k} (\chi) \chi (x) & \text { if } x \in \mathrm{A} _ {k} \\ 0 & \text { otherwise. } \end{array} \right.
$$

我们用 $E_{\varepsilon}$ 表示由函数 $(e_{k,\chi})_{k\in\mathbf{N},\chi\in\mathbf{B}_{k}}$ 生成的 E 的闭子空间。这是一个可数型的复巴拿赫空间。习题的其余部分旨在证明：对 $\varepsilon$ 的适当选取，空间 $\mathrm{E}_{\varepsilon}$ 不具有逼近性质；它不拥有巴拿赫基。

**c)** 对 $k \in N$ 和 $\chi \in B_{k}$，存在一个连续线性形式 $\lambda_{k,\chi} \in E_{\varepsilon}'$，使得对每个 $f \in E_{\varepsilon}$，

$$
\lambda_ {k, \chi} (f) = \frac {1}{\operatorname{Card} (\mathrm{A} _ {k})} \sum_ {x \in \mathrm{A} _ {k}} \varepsilon_ {k} (\chi) \chi (x ^ {- 1}) f (x).
$$

对 $k \geqslant 1$ 和 $f \in \mathrm{E}_{\varepsilon}$ ，我们有

$$
\lambda_ {k, \chi} (f) = \frac {2}{\operatorname{Card} (\mathrm{A} _ {k})} \sum_ {x \in \mathrm{A} _ {k}} \iota_ {k} (\chi) (x ^ {- 1}) f (x).
$$

**d)** 对每个 $k \in N$ ，用 $\beta_{k}$ 表示 $\mathcal{L}(E_{\varepsilon})$ 上由下式定义的连续线性形式

$$
\beta_ {k} (u) = \frac {1}{2 ^ {k}} \sum_ {\chi \in \mathrm{B} _ {k}} \lambda_ {k, \chi} (u (e _ {k, \chi})).
$$

我们有 $\beta_{k}(1_{\mathrm{E}_{\varepsilon}}) = 1$

**e)** 设 $u \in \mathcal{L}(\mathrm{E}_{\varepsilon})$ 且 $k \in \mathbf{N}$ 。我们有

$$
\beta_ {k + 1} (u) - \beta_ {k} (u) = \frac {1}{\operatorname{Card} \left(\mathrm{A} _ {k}\right)} \sum_ {x \in \mathrm{A} _ {k}} u \left(\varphi_ {k, x}\right) (x)
$$

其中，对 $x \in \mathrm{A}_k$ ，我们令

$$
\varphi_ {k, x} = \frac {1}{2 ^ {k + 1}} \sum_ {\chi \in B _ {k + 1}} \iota_ {k + 1} (\chi) (x ^ {- 1}) e _ {k + 1, \chi} - \frac {1}{2 ^ {k}} \sum_ {\chi \in B _ {k}} \varepsilon_ {k} (\chi) \chi (x ^ {- 1}) e _ {k, \chi}.
$$

我们有 $|\varphi_{k,x}(y)| \leqslant c'(k + 1)^{1/2}2^{-k/2}$，对 $(x,y) \in \mathrm{A}_k^2$ 成立。

**f)** 存在一个实数 $c'' \geqslant c'$，使得对每个 $k \geqslant 1$ ，存在一个函数 $\varepsilon_k \colon B_k \to \{-1,1\}$，满足 $|\varphi_{k,x}(y)| \leqslant c''3(k+1)^{1/2}2^{-k/2}$ 对 $(x,y) \in A_k \times A_{k-1}$ 成立。（应用 a) 的第一个不等式。）我们现在假设 $\varepsilon = (\varepsilon_k)$ 满足这些性质。

**g)** 对每个 $k \in \mathbf{N}$ 和 $x \in \mathrm{A}_k$ ，我们有 $\| \varphi_{k,x} \| \leqslant c''(k + 1)^{1/2} 2^{-k/2}$ 。

**h)** 设 K 是 $E_{\varepsilon}$ 的子集，其元素为 $e_{0,\chi_{0}}$（其中 $\chi_{0}$ 是 $B_{0}$ 的唯一元素）以及函数 $(k+1)^{2}\varphi_{k,x}$（$k\in N$，$x\in A_{k}$）。集合 K 在 $E_{\varepsilon}$ 中是相对紧的，且我们有

$$
| \beta_ {k + 1} (u) - \beta_ {k} (u) | \leqslant \frac {1}{(k + 1) ^ {2}} \sup _ {x \in K} \| u (x) \|
$$

对所有 $k \in \mathbf{N}$ 和每个 $u \in \mathcal{L}(\mathrm{E}_{\varepsilon})$ 成立。

**i)** 序列 $(\beta_{k})_{k\in \mathbf{N}}$ 在赋有逐点收敛拓扑的空间 $\mathcal{L}(\mathrm{E}_{\varepsilon})$ 的对偶中收敛。用 $\beta$ 表示它的极限。对每个 $u\in \mathcal{L}(\mathrm{E}_{\varepsilon})$ ，我们有 $|\beta (u)|\leqslant 3\sup_{x\in \mathrm{K}}\| u(x)\|$ 。

**j)** 我们有 $\beta(1_{\mathrm{E}_{\varepsilon}})=1$，且 $\beta(u)=0$（若 $u$ 是有限秩的）。

$k)$ 空间 $\mathrm{E}_{\varepsilon}$ 不具有逼近性质。

**l)** 设 $p \in]2, +\infty[$ 。我们赋给 A 计数测度，并用 $E_{\varepsilon}^{p}$ 表示 $L^{p}(A)$ 的由 $(e_{k,\chi})_{k \in \mathbf{N}, \chi \in \mathrm{B}_{k}}$ 生成的闭子空间。空间 $E_{\varepsilon}^{p}$ 不具有逼近性质。（验证 $\varphi_{k,x}$ 的支撑的基数 $\leqslant 21 \cdot 2^{k}$，并由此推出 $\|\varphi_{k,x}\|_{p} = \mathrm{O}((k+1)^{1/2}2^{-k(p-2)/2p})$ 对 $k \in N$ 和 $x \in A_{k}$ 成立。）

## 解答

**a)** 对取值于区间 $[a,b]$、均值为零的实随机变量 $T$，函数 $\log\mathbb E(e^{xT})$ 的二阶导数是指数加权后的方差，至多 $(b-a)^2/4$，且在 $0$ 的值和一阶导数为零。故 $\mathbb E e^{xT}\le e^{(b-a)^2x^2/8}$。代入 Rademacher 分布和题设取值为 $-1,2$ 的中心化分布，分别得 $\mathbb E e^{xT}\le e^{x^2/2}$ 与 $(e^{2x}+2e^{-x})/3\le e^{2x^2}$。独立性给出对实系数、$\sum|a_i|^2=1$，$\mathbb E e^{\lambda|\sum a_iT_i|}\le 2e^{2\lambda^2}$，而第一种分布有更强的 $2e^{\lambda^2/2}$。Markov 不等式取 $\lambda=t/4$ 给出尾界 $2e^{-t^2/8}$。对复系数分别应用于实部和虚部，得 $4e^{-t^2/16}$。令 $t=c\sqrt{\log N}$，例如取 $c\ge8$，即得两个所求的严格界；$N=1$ 时右端大于 $1$，也成立。

**b)** 记 $M=|A_k|=3\cdot2^k$。独立选择各 $f_k(\chi)\in\{-1,2\}$，令 $2$ 的概率为 $1/3$。对固定 $x$，a) 用于系数 $\chi(x)$，给出超过 $c\sqrt{M\log M}$ 的概率小于 $c/M^3$。对全部 $x$ 取并，充分大 $k$ 时总概率小于 $1$，故有一个选择同时满足这些界。其和 $S$（取 $x=0$）是 $3$ 的倍数。把 $|S|/3$ 项从 $2$ 改为 $-1$，或反方向改动，视 $S$ 的符号而定，就使总和为零；每个 Fourier 和的改变量至多 $|S|$。有限个小 $k$ 任取平衡配置并增大常数。由 $\sqrt{M\log M}=O(\sqrt{k+1}\,2^{k/2})$ 得所求；计数与零和一起给出 $|B_k|=2^k,|C_k|=2^{k+1}$。

**c)** 按 $A_k$ 上的角色正交性，第一公式在生成元上的值为
$$
\lambda_{k,\chi}(e_{j,\psi})=\mathbf1_{\{j=k,\ \psi=\chi\}}.
$$
的确，在 $A_k$ 上只有第 $k$ 层（角色在 $B_k$）和第 $k+1$ 层（角色经双射落在 $C_k$）的生成元非零。于是 $\lambda$ 连续且范数至多 $1$。在 $A_{k-1}$ 上，$\iota_k(\chi)$ 对相同生成元取出相同系数。故第二公式的求和域应为 $A_{k-1}$，归一化系数为 $1/|A_{k-1}|=2/|A_k|$，印本误印为在 $A_k$ 上求和。两式在稠密生成空间上一致，故在全空间一致。

**d)** $\lambda_{k,\chi}(e_{k,\chi})=1$，故 $\beta_k(1)=2^{-k}|B_k|=1$。公式由有限个有界评价与泛函组成，故连续。

**e)** 对 $\beta_{k+1}$ 使用 c) 的第二式、对 $\beta_k$ 使用第一式，把两个在 $A_k$ 上的和合并，即为题中 $\varphi_{k,x}$ 的评价平均。对 $x,y\in A_k$，两层在 $y$ 上分别贡献
$$
\varphi_{k,x}(y)=2^{-k-1}\sum_{\chi\in C_k}\chi(y-x)
-2^{-k}\sum_{\chi\in B_k}\chi(y-x)
=-2^{-k-1}\sum_{\chi\in\widehat A_k}f_k(\chi)\chi(y-x).
$$
由 b) 得给定界。

**f)** 当 $y\in A_{k-1}$，只余 $-2^{-k}\sum_{\chi\in B_k}\varepsilon_k(\chi)\chi(-x)\iota_k(\chi)(y)$。各系数模为 $1$。令符号相互独立，用 a) 的 Rademacher 尾界，可使对固定 $(x,y)$ 超过 $c\sqrt{2^k\log(2^k)}$ 的概率小于 $c\,2^{-3k}$（此处阈值指未乘 $2^{-k}$ 的和）。所有点对数为 $|A_k||A_{k-1}|=O(2^{2k})$，故充分大 $k$ 时总坏事件概率小于 $1$。给有限个小 $k$ 增大一个统一常数，得同时适用的符号选择。

**g)** 只有 $A_{k-1},A_k,A_{k+1}$ 上可能非零。前两部分已估计。在 $A_{k+1}$ 上，值为
$$
2^{-k-1}\sum_{\chi\in B_{k+1}}\varepsilon_{k+1}(\chi)\iota_{k+1}(\chi)(-x)\chi(y),
$$
这是 f) 中第 $k+1$ 层相应和的复共轭（差一个无关符号），互换点位即可使用同一估计。增大 $c''$ 一次，吸收常数和小下标，得到所需范数界。

**h)** 由 g)，$(k+1)^2\|\varphi_{k,x}\|\to0$，对 $x\in A_k$ 一致。每层有限，故 $K$ 加上零向量后是紧集。由 e) 的平均公式，
$$
|\beta_{k+1}(u)-\beta_k(u)|\le\max_{x\in A_k}\|u\varphi_{k,x}\|
\le(k+1)^{-2}\sup_{z\in K}\|uz\|.
$$

**i)** h) 给出对每个 $u$ 的绝对收敛望远镜，故 $\beta(u)=\lim_k\beta_k(u)$ 存在。因 $\|\lambda_{0,\chi_0}\|\le1$，有 $|\beta_0(u)|\le\sup_{z\in K}\|uz\|$；再用 $\sum_{j\ge1}j^{-2}<2$ 得到常数 $3$。它因此在紧收敛拓扑下连续。这里印本说在“逐点拓扑的对偶”中收敛，准确含义只能是 $\beta_k$ 对每个 $u$ 的数值收敛。极限本身不在逐点拓扑的连续对偶中，因为 j) 表明它消去逐点稠密的有限秩算子却不消去恒等。有限秩算子的逐点稠密性来自在给定有限多个向量的张成空间上选取连续投影。

**j)** 第一式由 d) 取极限。对秩一 $u=\ell(\cdot)f$，有 $|\ell(e_{k,\chi})|\le\|\ell\|$，且 $|\lambda_{k,\chi}(f)|\le\sup_{A_k}|f|$。因为 $E_\varepsilon$ 是有限支撑生成元的范数闭包，$f$ 在无穷远处趋零，故 $\beta_k(u)\to0$。线性性给所有有限秩算子。

**k)** 由 i)、j)，连续泛函 $\beta$ 在紧收敛拓扑下把恒等与有限秩算子的闭包分离。因此没有逼近性质；由习题 13(c) 也没有 Schauder 基。

**l)** 在计数测度下，支撑覆盖的三层大小之和至多 $|A_{k-1}|+|A_k|+|A_{k+1}|\le21\cdot2^k$。由 g) 得 $\|\varphi_{k,x}\|_p=O(\sqrt{k+1}\,2^{-k(p-2)/(2p)})$。故 h) 的相对紧集构造在 $E_\varepsilon^p$ 仍成立。各评价满足 $|f(x)|\le\|f\|_p$，c)–e) 的系数公式由连续性仍成立；从而 h)–i) 的望远镜论证在此给出紧收敛连续的 $\beta$，并有 $\beta(1)=1$。对秩一 $u=\ell(\cdot)f$，$\|e_{k,\chi}\|_p=O(2^{k/p})$，而 Hölder 不等式给出 $|\lambda_{k,\chi}(f)|\le |A_k|^{-1/p}\|f|_{A_k}\|_p$。乘积统一为 $O(\|\ell\|\,\|f|_{A_k}\|_p)$，趋于零。故同样消去所有有限秩算子，从而此空间也没有逼近性质。

---

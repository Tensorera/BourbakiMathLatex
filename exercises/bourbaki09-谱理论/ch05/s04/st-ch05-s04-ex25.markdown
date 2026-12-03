## 题面

设 G 为赋有左哈尔测度 $\nu$ 的局部紧群，$K \subset G$ 为赋有规范化哈尔测度 $\mu$ 的 G 的紧子群。

我们用 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 表示由函数 $\varphi \in \mathcal{H}(\mathrm{G})$ （满足 $\varphi (k_1gk_2) = \varphi (g)$ ，对所有 $g\in \mathrm{G}$ 与每个 $(k_{1},k_{2})\in \mathrm{K}\times \mathrm{K}$ ）所成的空间。

空间 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 是代数 $\mathcal{M}_c(\mathrm{G})$ 的一个含幺子代数；我们称 $(\mathrm{G},\mathrm{K})$ 为盖尔范德对，如果代数 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 是交换的。$a)$ 映射 $u^{\mathrm{K}}$ 把 $f$ 对应到函数 $f^{\mathrm{K}}$ （由

$$
f ^ {\mathrm{K}} (g) = \int_ {\mathrm{K} \times \mathrm{K}} f (k _ {1} g k _ {2}) d (\mu \otimes \mu) (k _ {1}, k _ {2})
$$

所定义）；它是 $\mathcal{K}(\mathrm{G})$ 中的一个投影算子，其像为 $\mathcal{H}(\mathrm{G},\mathrm{K})$ 。

**b)** 设 $f\in \mathcal{K}(\mathrm{G})$ 。我们有

$$
\int_ {\mathrm{G}} f (g) d \nu (g) = \int_ {\mathrm{G}} f ^ {\mathrm{K}} (g) d \nu (g)
$$

并且 $(f\varphi)^{\mathrm{K}} = f^{\mathrm{K}}\varphi$ 对每个函数 $\varphi \in \mathcal{H}(\mathrm{G},\mathrm{K})$ 成立。

**c)** 设 $C \subset G$ 为紧子集。存在函数 $\varphi \in \mathcal{H}(G, K)$ ，使得 $\varphi(x) = 1$ 对所有 $x \in C$ 成立。

**d)** 设 (G,K) 为盖尔范德对。群 G 是幺模的。（注意 G 的模属于 $\mathcal{H}(\mathrm{G},\mathrm{K})$ ，并把 $\varphi \in \mathcal{H}(\mathrm{G},\mathrm{K})$ 的积分解释为适当选取的卷积在 $e$ 处的值。）

**e)** 假设存在连续对合 $\theta\colon\mathrm{G}\to\mathrm{G}$ ，使得 $\mathrm{K}\theta(x)\mathrm{K}=\mathrm{K}x^{-1}\mathrm{K}$ 对所有 $x\in\mathrm{G}$ 成立。则 (G,K) 是盖尔范德对。（验证映射 $f\mapsto\nu(f\circ\theta)$ （在 $\mathcal{K}(\mathrm{G})$ 上）是 G 上的一个左哈尔测度，进而它等于 $\underline{\nu}$ ；推出 $(f*g)\circ\theta=(f\circ\theta)*(g\circ\theta)$ ，并与公式 $f*g=\check{g}*f$ 比较。）

**f)** 若 G 是紧的，则 $(\mathbf{G} \times \mathbf{G}, \Delta)$ 是盖尔范德对，其中 $\Delta$ 是 $G \times G$ 的对角子群，即同态 $x \mapsto (x, x)$ （从 G 到 $G \times G$ ）的像。

## 解答

写 $m=\mu_K$ 并把它看成 $G$ 上的测度。$\mathcal H(G,K)$ 应理解为 $K$ 双不变的连续紧支撑函数。它是卷积子代数，因为 $m*m=m$，且其各元素作为测度满足 $m*f*m=f$。若 $K$ 不是开子群，一般没有属于这个函数子代数的卷积单位；单位 $m$ 属于双不变测度代数，未必有关于 $\nu$ 的密度。例如取 $G=\mathbb R,K=\{0\}$，卷积单位是 Dirac 测度，不能是连续函数。以下不需要这个函数代数含单位。

**(a)** 从左右分别平均得出 $f^K$ 双不变；若 $f$ 本就双不变，则平均不改变它。结果连续且支撑含于紧集 $K(\operatorname{supp}f)K$，故给出所述投影。

**(b)** 模函数在紧群 $K$ 上为一，因此关于 $\nu$ 的积分在左右乘 $K$ 时都不变。Fubini 定理完成积分恒等式，而双不变 $\varphi$ 在积分点总有 $\varphi(k_1gk_2)=\varphi(g)$，可提出平均号外。

**(c)** 取一个连续紧支撑函数，在紧集 $KCK$ 上恒为一，利用局部紧空间的截断构造即可。用 (a) 平均后，在 $C$ 上仍恒为一。

**(d)** 设卷积交换。给任一非负 $\varphi\in\mathcal H(G,K)$，取 $\psi$ 在 $\operatorname{supp}\varphi$ 及其逆集上恒为一。比较 $(\varphi*\psi)(e)$ 与 $(\psi*\varphi)(e)$ 得
$$
\int_G\varphi(x)\,d\nu(x)=\int_G\varphi(x^{-1})\,d\nu(x).
$$
对右侧用 Haar 测度的反演公式，差为 $\varphi$ 对模函数（或其逆，视约定）减一的积分。模函数连续且双不变；若在某处不同于一，可在同号开集内取非零的非负紧支撑函数并作双平均，得到一项不可能为零的积分。故模函数恒为一。

**(e)** 按照提示，$\theta$ 应是连续的对合群自同构，而仅是连续对合不够。否则任意群都可取 $\theta(x)=x^{-1}$，例如取非交换有限群、$K=\{e\}$ 即会错误地得到交换的群代数。若 $\theta$ 为对合自同构，则 Haar 测度经其推前仍为左 Haar 测度，且比例常数的平方为一，所以保持 $\nu$。模函数也由自同构保持，又由双陪集条件在 $\theta(x)$ 上取 $x$ 处的倒数，故 $G$ 幺模。对双不变函数有 $f\circ\theta=\check f$，其中 $\check f(x)=f(x^{-1})$。自同构拉回保持卷积，而在幺模群上反演拉回反转卷积次序。因此 $\check f*\check g=\check g*\check f$，反演双射即得交换性。

**(f)** 在 $G\times G$ 上取交换两因子的自同构。对角子群的双陪集由 $a b^{-1}$ 的共轭类决定：右乘对角可先把 $(a,b)$ 化为 $(a b^{-1},e)$，之后左、右联合作用恰为共轭。交换坐标把 $a b^{-1}$ 换成逆元，故满足 (e)。

---

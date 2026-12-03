## 题面

假设 $k$ -代数 $\mathbf{A}$ 允许一个增广 $\pi : \mathbf{A} \to k$ （X，第 196 页，习题 27），而且此外， $\mathbf{A}$ 是一个投射 $k$ -模。我们用 I 表示 $\pi$ 的核。设 $\mathbf{M}$ 为一个左 $\mathbf{A}$ -模。

a) 设 $(\mathcal{E}):0\to M_{(\pi)}\stackrel{i}{\to}\mathbf{B}\stackrel{p}{\to}\mathbf{A}\to 0$ 为 $\mathbf{A}$ 被 $(\mathbf{A},\mathbf{A})$ -双模 $M_{(\pi)}$ 的一个扩张（X，第 196 页，习题 27）；我们用 $\overline{\mathbf{B}}$ 表示 $\mathbf{B}$ 的由元素 $b\in \mathbf{B}$ 组成的理想，这些元素满足 $p(b)\in I$ 。我们有 $i(m)b = 0$ ，对 $m\in \mathbf{M}$ 与 $b\in \overline{\mathbf{B}}$ ；于是 $\overline{\mathbf{B}}$ 具有一个左 $\mathbf{A}$ -模结构，使得 $p(\beta)b = \beta b$ 对 $\beta \in \mathbf{B}$ , $b\in \overline{\mathbf{B}}$ 成立。证明存在一个 $\mathbf{A}$ -模的正合列 $0\to \mathrm{M}\to \overline{\mathrm{B}}\to I\to 0$ ；我们用 $\theta (\mathcal{E})$ 表示该正合列在 $\operatorname {Ext}_{\mathbf{A}}^{1}(I,\mathbf{M})$ 中的类。

b) 证明 $\theta$ 定义了一个从 $\mathrm{Ex}_{k}(\mathbf{A},\mathbf{M}_{(\pi)})$ 到 $\mathrm{Ext}_{\mathbf{A}}^{1}(I,\mathbf{M})$ 的映射。证明图表的交换性：

$$
\begin{array}{c c c} \operatorname{Ex} _ {k} (\mathbf {A}, \mathbf {M} _ {(\pi)}) & \stackrel {{\theta}} {{\longrightarrow}} & \operatorname{Ext} _ {\mathbf {A}} ^ {1} (I, \mathbf {M}) \\ \downarrow^ {c} & & \downarrow^ {- \delta} \\ \mathbf {H} ^ {2} (\mathbf {A}, \mathbf {M} _ {(\pi)}) & \stackrel {{\varphi}} {{\longrightarrow}} & \operatorname{Ext} _ {\mathbf {A}} ^ {2} (k, \mathbf {M}) \end{array}
$$

其中 δ 是由正合列 $0 \rightarrow I \rightarrow A \xrightarrow{\pi} k \rightarrow 0$ 推出的连接同态，而 φ 是借助标准分解进行计算而得到的同构（X，第 196 页，习题 27，b））。由此推出 θ 是群的同构。

## 解答

**a)** $i(m)b=i(m\cdot p(b))=\pi(p(b))i(m)=0$ 对 $b\in\bar B$ 成立。所以以 $\beta$ 左乘 $b$ 只依赖 $p(\beta)$，并因结合律给出左 $A$-模结构。限制 $p$ 得到 $\bar B\to I$ 的满射，核仍为 $i(M)$，而 $i$ 的 $A$-线性由扩张相容式给出。

**b)** 等价扩张的同构限制到 $\bar B$ 并在核及靶上诱导恒等，故类 $\theta$ 良定义。选一个满足 $s(1)=1$ 的 $k$-线性截面，由习题 1 的调整总可做到。用标准化 bar 分解 $P_j=A\otimes_k I^{\otimes j}$。它是投射分解，因为 $I$ 为投射 $k$-模 $A$ 的直因子，且标准化 bar 复形有通常的 $k$-线性收缩。$P_1\to I$ 的提升 $\ell:P_1\to\bar B$ 由 $\ell(1[b])=s(b)$ 定义，对 $a,b\in I$ 有
$$
\ell d(1[a|b])=s(a)s(b)-s(ab)=i(f(a,b)).
$$

为核对题图的负号，可用内射分解 $M\hookrightarrow J^0\to J^1\to\cdots$。取 $h:\bar B\to J^0$ 延拓 $M$ 的包含，再令 $z:I\to J^1$ 为 $d_J h$ 的因子，它表示 $\theta$。取 $\tilde z:A\to J^1$ 延拓 $z$，故 $d_J\tilde z$ 的因子表示 $\delta\theta$。在总 $\operatorname{Homgr}(P,J)$ 中，次数为一的 $h\ell$ 与 $\tilde z$ 的微分之差为 $i_J f-d_J\tilde z$，因为 $d_J h\ell=\tilde z d_1$，而 $h\ell d_2=i_J f$。所以无符号 bar 代表 $f$ 与 $\delta\theta$ 计算的是同一个提升缺陷。在本书的 $\operatorname{Homgr}$ 约定中，普通 bar 上链转成 $\operatorname{Homgr}$ 代表时在度 $j$ 乘 $(-1)^{j(j+1)/2}$（微分为 $d_J g-(-1)^j g d_P$），在度二所乘为 $-1$。因此题示比较同构满足 $\varphi c=-\delta\theta$。若把无符号 bar 代表直接作为 Ext 的惯例，则同一计算相应写成正号。

$A$ 作为左 $A$-模投射，故从 $0\to I\to A\to k\to0$ 得到 $\delta:\operatorname{Ext}_A^1(I,M)\to\operatorname{Ext}_A^2(k,M)$ 是同构。$\varphi$ 和习题 1 的 $c$ 也为同构，交换图即给出 $\theta$ 是群同构。

---

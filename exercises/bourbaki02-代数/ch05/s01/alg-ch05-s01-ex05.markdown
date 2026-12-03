## 题面

\* 设 $\mathfrak{P}$ 为素数的集合，并令 $\mathbf{A} = \prod_{p\in \mathfrak{P}}\mathbf{F}_p$ 。对于每个滤子 $\mathfrak{F}$ （$\mathfrak{P}$ 上的）

（一般拓扑学，I，第 57 页）用 $m_{\mathfrak{F}} \subset \mathbf{A}$ 表示由满足如下条件的 $u = (u_p)_{p \in \mathfrak{P}}$ 组成的集合：$p \in \mathfrak{P}$ 中使 $u_p = 0$ 成立的那些 p 组成的集合是 $\mathfrak{F}$ 的一个成员。证明 $m_{\mathfrak{F}}$ 是一个理想，并且我们由此得到 $\mathbf{A}$ 的异于 $\mathbf{A}$ 的理想与 $\mathfrak{P}$ 上的滤子之间的一个双射。设 $\mathfrak{F}$ 是 $\mathfrak{P}$ 上的一个在离散拓扑中不具有极限的超滤子（一般拓扑学，I，第 60 页）。证明 $\mathbf{A}/m_{\mathfrak{F}}$ 是一个特征为 0 的域，同构于 $\mathbf{C}$ 的一个子域。 \*

## 解答

记 $Z(a)=\{p:a_p=0\}$。若 $Z(a),Z(b)\in\mathfrak F$，则 $Z(a-b)$ 包含其交，故仍在滤子中。$Z(ac)$ 总包含 $Z(a)$，故 $m_{\mathfrak F}$ 是理想，且因 $\varnothing\notin\mathfrak F$ 而不含 $1$。

对 $J\subseteq\mathfrak P$，令 $e_J$ 在 $J$ 上为 $0$、其余处为 $1$。真理想 $m$ 所对应的族为 $\{J:e_J\in m\}$。它含整个 $\mathfrak P$ 而不含空集。若 $J\subseteq J'$，则 $e_{J'}=e_{J'}e_J$。又 $e_{J\cap J'}=e_J+e_{J'}-e_Je_{J'}$，故这确是滤子。每个 $a$ 是 $e_{Z(a)}$ 与一个单位的乘积，因为其非零坐标可逐点保留，零坐标处可补 $1$。因此 $a\in m$ 当且仅当 $e_{Z(a)}\in m$，两个构造互逆。

若 $\mathfrak F$ 是超滤子，取 $a$ 的非零剩余类。此时 $Z(a)\notin\mathfrak F$，故其补集在滤子内。令 $b_p=a_p^{-1}$ 在 $a_p\ne0$ 时成立，在其余处取 $0$。于是 $1-ab$ 的零集是该补集，故 $b$ 给出 $a$ 的逆。商因此为域。

在离散拓扑中，超滤子收敛到 $p$ 当且仅当含单点 $\{p\}$。这里它没有极限，所以不含任何有限集。每个非零整数 $n$ 的像在积环中的零集只含 $n$ 的素因子，故它在商中仍非零。商的特征因此为零。

最后该商的基数至多为连续统，因为它是可数个有限集合的积的商。$\mathbb C$ 在 $\mathbb Q$ 上的超越次数等于连续统：若超越基的基数较小，则它生成的有理函数域及任何代数扩张的基数都至多为该基数与 $\aleph_0$ 的较大者，与 $\mathbb C$ 的基数矛盾。取该商在 $\mathbb Q$ 上的一个超越基，将它单射到 $\mathbb C$ 的一个超越基。这先给出有理函数子域的嵌入，再利用 $\mathbb C$ 代数闭，将嵌入延拓到整个代数扩张。因此该商同构于 $\mathbb C$ 的一个子域。

---

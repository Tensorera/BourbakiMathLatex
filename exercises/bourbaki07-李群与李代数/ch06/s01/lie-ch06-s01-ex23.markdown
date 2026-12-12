## 题面

**第 23 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 R 为约化根系，X 为 P(R) 的一个子集。若 X 满足下述条件，则称 X 是饱和的：

**(S)** 对所有 $p \in \mathbf{X}, \alpha \in \mathbb{R}$ 以及 $i \in \mathbf{Z}$，只要 $i$ 介于 0 与 $\langle p, \alpha \rangle$ 之间，就有 $p - i\alpha \in \mathbf{X}$。

**a)** 证明每个饱和子集在 R 的 Weyl 群 W 下稳定。

**b)** 证明，对 P(R) 的任意子集 A，都存在包含 A 的 P(R) 的最小饱和子集 S(A)。

**c)** 令 C 为 R 的一个室，令 $p \in \mathrm{P}(\mathrm{R}) \cap \overline{\mathrm{C}}$ 为支配权。令 $S(p)$ 为包含 p 的 $\mathrm{P}(\mathrm{R})$ 的最小饱和子集。~令 $\Sigma(p)$ 为满足下述条件的元素 $p' \in \mathrm{P}(\mathrm{R})$ 的集合：

**(i)** $p \equiv p' \mod Q(R)$ .

**(ii)** 对所有 $w \in \mathbf{W}$，$w(p') \leqslant w$（相对于由 C 定义的序关系）。

证明 $\Sigma(p)$ 是有限的，包含 p，并且是饱和的。由此推出 $S(p)$ 包含于 $\Sigma(p)$。

**d)** 证明，若 $\alpha$ 是 R 的最长元素，则 $S(\alpha) = R \cup \{0\}$。

## 解答

条件 (S) 中的配对是 \(\langle p,\alpha^\vee\rangle\)。c) 的 (ii) 应为对所有 \(w\) 有 \(w(p')\le p\)，以权 \(p\) 为上界。

a) 取 (S) 的端点 \(i=\langle p,\alpha^\vee\rangle\)，即得 \(s_\alpha p\in X\)。各根反射生成 \(W\)，于是 \(X\) 稳定。

b) 全权格本身饱和；任意饱和集的交仍饱和，因此取包含 \(A\) 的所有饱和集之交。

c) 先证 \(p\in\Sigma(p)\)。对任意约化词 \(w=s_{i_1}\cdots s_{i_k}\)，\(p-wp\) 可望远镜展开成各 \(\langle p,\alpha_{i_j}^\vee\rangle s_{i_1}\cdots s_{i_{j-1}}\alpha_{i_j}\) 之和；系数非负且这些根为正，所以 \(wp\le p\)。若 \(q\in\Sigma(p)\)，选一个支配共轭 \(v=wq\)，由 \(v\le p\) 得
\[
\|p\|^2-\|v\|^2=(p+v|p-v)\ge0,
\]
因为 \(p,v\) 支配，\(p-v\) 是简单根的非负组合。故 \(\Sigma(p)\) 在离散的权格中有界而有限。集合按定义 \(W\)-稳定，且它在每个根格陪集内由所有闭线性锥条件 \(w(q)\in p-\sum_i\mathbb R_{\ge0}\alpha_i\) 给出。所以若含 \(q\)，也含 \(s_\alpha q\)，连线的每个中间根格点仍满足这些条件，恰证饱和。最小性即给 \(S(p)\subset\Sigma(p)\)。

d) 题给的 \(R\cup\{0\}\) 结论需要 \(R\) 不可约；一般的正确结论是把 \(R\) 换成包含 \(\alpha\) 的不可约分支。例如 \(A_1\times A_1\) 的两分支互相正交，从任一根出发只得到自身分支的两根和原点。

在不可约分支内，根串命题和同直线的 \(\{\alpha,-\alpha\}\) 表明，根集加 \(0\) 是饱和的（任意两根方向的反射端点之间的整数步仍为根，或在穿过原点时为零）。故 \(S(\alpha)\) 不出该集合，由稳定性含所有长根，亦在 \(\alpha\) 自身方向含 \(0\)。若有短根，连通性保证有相邻的长简单根 \(\beta\) 和短简单根 \(\gamma\)。归一化短根平方长为 \(1\)，长根平方长为 \(r\in\{2,3\}\)，则 \(\langle\beta,\gamma^\vee\rangle=-r\)。由饱和性 \(\beta+\gamma\in S(\alpha)\)，其平方长为 \(r+1-r=1\)，所以是短根。所有短根同属一个 Weyl 轨道，遂都在 \(S(\alpha)\)。

---

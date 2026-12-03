## 题面

设 $k$ 是一个交换环，A 是一个 $k$-代数。

a) 证明可逆 $(\mathrm{A},\mathrm{A})_k$-双模（No. 8）的同构类之集，赋以乘法律 $[\mathrm{P}][\mathrm{Q}] = [\mathrm{P}\otimes_{\mathrm{A}}\mathrm{Q}]$，是一个群；我们把它记作 $\mathcal{P}_k(\mathrm{A})$。

b) 设 G 是 k-代数 A 的自同构群；对 $g \in G$，用 $A_{g}$ 表示左 A-模 $A_{s}$，赋以由 $x \cdot a = x g(a)$ 定义的右 A-模结构。证明映射 $g \mapsto [A_{g}]$ 是从 G 到 $\mathcal{P}_{k}(A)$ 的群同态，其核为内自同构子群。

c) 设 $\mathbf{Z}$ 是 $\mathbf{A}$ 的中心；定义一个正合列

$$
1 \to \mathcal {P} _ {\mathrm{Z}} (\mathrm{A}) \to \mathcal {P} _ {k} (\mathrm{A}) \to \mathrm{G}.
$$

若代数 A 是交换的，群 $\mathcal{P}_{k}(\mathrm{A})$ 是 G 与 $\mathcal{P}_{\mathrm{A}}(\mathrm{A})$ 的半直积。

## 解答

**a)** 张量积对双模同构类定义良好，并由张量积结合律满足群乘法的结合律。正则双模 $A$ 给出单位，逆双模给出逆元。若 $P$ 的左右 $k$-作用相同，其逆 $Q$ 也是如此：对 $c\in k$，将 $(cq-qc)\otimes p$ 映到 $Q\otimes_A P\simeq A$，利用 $cp=pc$ 及 $c$ 在 $A$ 中居中，得其像为零。与可逆双模张量是忠实等价，故 $cq=qc$。所以所述类确实成群。

**b)** 映射 $A_g\otimes_A A_h\to A_{gh}$、$x\otimes y\mapsto xg(y)$ 为双模同构，其逆为 $z\mapsto z\otimes1$。故 $g\mapsto[A_g]$ 是群同态。左 $A$-模同构 $A_g\to A$ 必为右乘某个 $u\in A^\times$。它保持右作用恰当且仅当 $g(a)u=ua$ 对所有 $a$ 成立，即 $g$ 由 $u$ 内共轭给出。反之这样的 $u$ 也给出双模同构，故核正为内自同构群。

**c)** 一般情形的自然目标是 $\operatorname{Aut}_k(Z)$，其中 $Z=Z(A)$。左右乘分别将 $Z$ 同构到 $\operatorname{End}_{A-A}(P)$：用 $P$ 的逆双模作张量，将其中任一作用化为正则双模 $A$ 上的中心作用。因此有唯一自同构 $\sigma_P$ 满足 $pz=\sigma_P(z)p$，且它固定 $k$ 的像。对张量积逐次移过两个因子得到 $\sigma_{P\otimes Q}=\sigma_P\circ\sigma_Q$。核正是左右 $Z$-作用一致的双模类，得到
$$
1\longrightarrow\mathcal P_Z(A)\longrightarrow\mathcal P_k(A)
\longrightarrow\operatorname{Aut}_k(Z).
$$
题面若沿用 b) 的 $G=\operatorname{Aut}_k(A)$，这里的中心作用一般不能提升到 $G$。例如 $A=k\times\mathbf M_2(k)$（$k$ 为域），两因子森田等价，可用两方向的矩形矩阵双模作非对角分量，得到交换两个中心分量的可逆双模；但 $A$ 的自同构不能交换两个不同维数的因子。

当 $A$ 交换时 $Z=A$，上式目标就是 $G$，且 b) 的映射是该同态的截面，因为 $1\cdot z=g(z)$ 于 $A_g$。故该列分裂，$\mathcal P_k(A)\simeq\mathcal P_A(A)\rtimes G$。

---

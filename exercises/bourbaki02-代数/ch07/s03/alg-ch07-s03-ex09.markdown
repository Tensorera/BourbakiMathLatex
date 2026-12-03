## 题面

设 $\mathbf{A}$ 为主理想整环，且设 $\mathbf{M}$ 为 $\mathbf{A}$ -模 $\mathbf{A}^{\mathbf{N}}$ 的对偶模。设 $f: \mathbf{M} \to \mathbf{A}^{\mathbf{N}}$ 为典范单射 $\mathbf{A}^{(\mathbf{N})} \to \mathbf{A}^{\mathbf{N}}$ 的转置映射（其中 $\mathbf{A}^{\mathbf{N}}$ 与 $\mathbf{A}^{(\mathbf{N})}$ 的对偶等同）。

a) 设 $\pi$ 为 A 的一个不可约元素，且令 $\varphi: \mathbf{A}^{\mathbf{N}} / \mathbf{A}^{(\mathbf{N})} \to \mathbf{A}$ 是一个线性形式；证明如果 $u \in \mathbf{A}^{\mathbf{N}} / \mathbf{A}^{(\mathbf{N})}$ 是某个元素 $(u_n) \in \mathbf{A}^{\mathbf{N}}$ （满足 $u_n \in (\pi^n)$ 对所有 $n$ ）的类，则 $\varphi(u) = 0$ 。如果 A 包含两个非相伴的不可约元素，则推出 $f$ 是单射的。（利用上述结论和贝祖恒等式，证明 $\mathbf{A}^{\mathbf{N}} / \mathbf{A}^{(\mathbf{N})}$ 的对偶为零。）

b) 给 A 赋予 VII 第 60 页习题 5 中所定义的拓扑。证明：若 $f(\mathbf{M})$ 不包含于 $\mathbf{A}^{(\mathbf{N})}$ ，则 A 是完备的。（将问题归结为证明：若 $\varphi : \mathbf{A}^{\mathbf{N}} \to \mathbf{A}$ 是一个线性形式，使得 $\varphi(e_n) \neq 0$ 对每个元素 $e_n$ （属于 $\mathbf{A}^{(\mathbf{N})}$ 的典范基）成立，则 $\operatorname{Im}(\varphi)$ 包含 A 中任意一个趋于 0 足够快的元素级数的和。）

c) 如果 A 包含两个非相伴的不可约元素，则从 $\mathbf{A}^{(N)}$ （相应地 $A^{N}$ ）到其双重对偶的典范映射是双射（利用 a) 和 b)）。

## 解答

a) 若 $u$ 有所述代表，任给 $k$，删去前 $k$ 项后各坐标都可除以 $\pi^k$，所以 $\varphi(u)\in\bigcap_k\pi^kA=0$。若 $\pi,\rho$ 是两个非相伴不可约元，对每个 $n$ 取 $a_n\pi^n+b_n\rho^n=1$；任意序列 $(x_n)$ 于是分解成两序列 $(a_n\pi^nx_n)$、$(b_n\rho^nx_n)$，其类全被 $\varphi$ 消去。转置映射的核是商模的对偶，故为零。

b) 在 $\varphi(e_n)$ 非零的坐标中选一列并重新编号。记 $a_n=\varphi(e_n)\ne0$，$\widehat A$ 为 $\pi$-进完备化。若 $b_n\in\pi^nA$，则从每个尾项向量整除以适当的 $\pi^n$ 得到
$$
\varphi((b_n))=\sum_n a_nb_n\quad\text{于 }\widehat A.
$$
可在任意选取的子列坐标上作此构造。选下标 $n_j$ 使 $s_j=n_j+v_\pi(a_{n_j})$ 严格递增，此举可能因为 $s_j\ge n_j$。对任意 $x\in\pi^{s_1}\widehat A$，递归选择 $b_{n_j}\in\pi^{n_j}A$，使第 $j$ 个部分和与 $x$ 模 $\pi^{s_{j+1}}\widehat A$ 相等。这是因为 $a_{n_j}/\pi^{v_\pi(a_{n_j})}$ 模任意 $\pi$ 幂都可逆，且 $A$ 模各 $\pi$ 幂映满 $\widehat A$ 的相应商。其余坐标取零。故 $x=\varphi((b_n))\in A$，即 $\pi^{s_1}\widehat A\subset A$。利用 $\pi^{s_1}\widehat A\cap A=\pi^{s_1}A$ 并约去 $\pi^{s_1}$（乘 $\pi$ 在完备化中单射，可由各有限商检验），得 $A=\widehat A$。

c) 若有 $\rho$ 与 $\pi$ 不相伴，则 $\rho$ 在每个 $A/\pi^nA$ 上可逆，这些逆在 $\widehat A$ 中相容；但 $\rho$ 在 $A$ 中不可逆，所以 $A$ 不完备。由 a)、b)，$f$ 把 $(A^{\mathbf N})^*$ 同构到 $A^{(\mathbf N)}$，其中满射到后者由有限坐标和给出。另一方向 $(A^{(\mathbf N)})^*=A^{\mathbf N}$ 是标准积识别；两个识别以逐坐标配对给出，故双重对偶的典范映射都为同构。

---

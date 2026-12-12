## 题面

¶ 设 X 是局部紧空间，T 是由满射组成的 C (X; X) 的一个子集。设 C 是 T 上的一个拓扑，它细于逐点收敛拓扑且 T 关于它是局部紧的，并考虑二元组 (T, C) 的下列性质：

(A) 
对所有 $u \in \mathbf{T}$ 与 $v \in \mathbf{T}$ ，有 $u \circ v \in \mathbf{T}$ ；且对每个 $u \in \mathbf{T}$ ，映射 $v \to u \circ v$ 与 $v \to v \circ u$ (从 $\mathbf{T}$ 到其自身)关于 $\mathfrak{C}$ 是连续的。

a) 假设 X 是紧且可度量化的，二元组 (T, C) 满足 (A)，且存在 X 的同胚所成的一个群 G，它在 T 中关于拓扑 C 稠密。证明 T 中双射所成的集 H 是 T 中一个贫集的余集。[首先利用习题 7 注意到 T 的每个点都有一个紧可度量化邻域（关于 C）。设 $(\mathbf{V}_{n})$ 是 G 的单位元 e 在 T 中的基本邻域系，设 $H_{n}$ 是所有这样的 $v \in T$ 所成的集：存在 $u \in T$ 使得 $v \circ u \in V_{n}$ ；注意 H 包含诸集 $H_{n}$ 的交。]

b) 证明在 $a$ 的假设下，$\mathbf{G} \times \mathbf{X}$ 上 (映射 $\pi: (u, x) \to u(x)$ (从 $\mathbf{T} \times \mathbf{X}$ 到 $\mathbf{X}$ 中)的)限制是连续的。[首先证明，只需证明对每个 $x_0 \in \mathbf{X}$ ，存在 $u_0 \in \mathbf{H}$ 使得 $\pi$ 在 $(u_0, x_0)$ 处连续，办法是证实这蕴含 $\pi$ 在 $(e, x_0)$ 处连续。若 $\mathbf{V}$ 是 $e$ 在 $\mathbf{T}$ 中的一个紧可度量化邻域，则接着利用 $a$ ) 与第 IX 章，§ 5，习题 23 证明：存在 $u_0 \in \mathbf{H} \cap \mathbf{V}$ 使得 $\pi$ 在 $(u_0, x_0)$ 处连续。]

## 解答

**(a)** \(\mathfrak C\) 细于豪斯多夫逐点拓扑，所以 \(T\) 豪斯多夫。各点有紧邻域；其在 \(\mathfrak C\) 下可度量化，由第 7 题应用于可分的 \(X\)。特别地，取单位 \(e\) 的可数递减开邻域基 \(V_n\)。

为检测单射性，提示中的乘法次序应改为 \(u\circ v\)。令
\[
 H_n=\{v\in T:\exists u\in T,\ u\circ v\in V_n\}.
\]
固定 \(u\) 的左复合连续，故 \(H_n\) 开。每个 \(v\in G\) 可取 \(u=v^{-1}\)，所以 \(H_n\) 稠密。若 \(v\) 在其交中，取 \(u_n\) 使 \(u_n\circ v\to e\) 关于 \(\mathfrak C\)，也就逐点。若 \(v(x)=v(y)\)，各 \(u_n\circ v\) 在 \(x,y\) 取相同值，取极限得 \(x=y\)。于是 \(v\) 单射，结合已设满射，\(v\in H\)。所以 \(T\setminus H\subset\bigcup_n(T\setminus H_n)\) 为第一纲。若按提示用 \(v\circ u\)，相同的等值纤维论证无法得到单射性。

**(b)** 固定 \(x_0\)。选 \(e\) 的一个紧邻域 \(K\)，令 \(O=\operatorname{int}_T K\)，这是局部紧豪斯多夫的 Baire 空间，且非空。对 \(j,m\ge1\)，在 \(O\) 中定义闭集
\[
 E_{jm}=\{t:d(t(x),t(x_0))\le 1/j
                  \text{ 对所有 }d(x,x_0)<1/m\}.
\]
它闭因为点评价连续，且由各 \(t\) 连续，有 \(\bigcup_mE_{jm}=O\)。故 \(\bigcup_m\operatorname{int}_O E_{jm}\) 对每个 \(j\) 都开且稠密。由 (a)，\(H\cap O\) 含稠密 \(G_\delta\) 集。在 \(O\) 中取 \(u_0\in H\) 同时属于所有上述开稠密集。则评价在 \((u_0,x_0)\) 联合连续：给定误差，选大 \(j\) 及 \(m\) 使 \(u_0\) 在 \(E_{jm}\) 的内部，用该条件控制 \(t(x)\) 到 \(t(x_0)\)，再用点评价连续性控制到 \(u_0(x_0)\)。

因 \(u_0\) 为紧豪斯多夫空间的连续双射，其逆连续。固定左复合作用 \(t\mapsto u_0\circ t\) 关于 \(\mathfrak C\) 连续，并把 \(e\) 送到 \(u_0\)。利用
\[
 t(x)=u_0^{-1}((u_0\circ t)(x))
\]
得评价在 \((e,x_0)\) 连续。再对每个 \(g\in G\) 用 \(t\mapsto g^{-1}\circ t\) 及 \(g\) 的连续性平移到 \((g,x_0)\)。故评价在 \(G\times X\) 连续。

---

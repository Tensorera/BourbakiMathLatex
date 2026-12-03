## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为希尔伯特空间，$\mathcal{P}(\mathrm{E})\subset \mathcal{L}(\mathrm{E})$ 为 E 中正交投影组成的集合。设 S 为 C 的一个普遍可测子集。我们用 $\mathcal{T}(\mathrm{S})$ 表示由满足 $\mathrm{T}\subset \mathrm{S}$ 的 C 的普遍可测子集 T 组成的集合。S 上一个取值于 E 的投影的测度是指一个映射 $\varpi$ （从 $\mathcal{T}(\mathrm{S})$ 到 $\mathcal{P}(\mathrm{E})$ ），它满足

**(i)** 我们有 $\varpi(\varnothing)=0$ 且 $\varpi(S)=1_{E}$ 。

**(ii)** 若 $(\mathrm{T}_{n})$ 是 $\mathcal{T}(\mathrm{S})$ 中两两不相交的集合的序列，且 T 是诸集合 $T_{n}$ 的并，则

$$
\varpi (\mathrm{T}) = \sum_ {n \in \mathbf {N}} \varpi (\mathrm{T} _ {n})
$$

在赋有逐点收敛拓扑的空间 $\mathcal{L}(\mathrm{E})$ 中成立。

对 E 上每个谱等于 S 的正规部分算子 u，以及对 $T \in \mathcal{T}(S)$ ，我们用 $p_{T,u}$ 表示由 T 定义的 u 的谱投影。

把 E 上谱为 S 的正规部分算子 $u$ 对应于映射 $\mathrm{T} \mapsto p_{\mathrm{T}, u}$ 的对应，是谱为 S 的正规部分算子之集与 S 上取值于 E 的投影的测度之集之间的一个双射。

## 解答

题面漏了谱测度的全支撑条件。例取 $E=\mathbb C$、$S=\{0,1\}$，定义 $\varpi(T)=1$ 当 $0\in T$，否则为 $0$。它满足 (i)、(ii)，但其对应算子为零，谱为 $\{0\}$。

准确地说，对于闭集 $S$，双射的右侧应限制为满足以下条件的投影值测度：对每个 $s\in S$ 和每个含 $s$ 的开邻域 $V$，均有 $\varpi(V\cap S)\ne0$。下面证明修正后的结论。

若 $A,B$ 不交，$\varpi(A)+\varpi(B)=\varpi(A\cup B)$ 是投影。两个正交投影之和仍为投影，只能是两者像正交（把平方恒等式用左、右的 $\varpi(A)$ 夹住即得）。分解集合遂得 $\varpi(A)\varpi(B)=\varpi(A\cap B)$。把 $\varpi$ 扩为 $\mathbb C$ 上的投影值测度 $P(B)=\varpi(B\cap S)$。其谱积分
$$
u=\int_{\mathbb C}z\,dP(z),\qquad
\operatorname{dom}u=\left\{x:\int_{\mathbb C}|z|^2\,d\langle x,P(z)x\rangle<\infty\right\}
$$
为正规闭算子，谱投影为 $P$。例如可先用分割成有界集合的截断定义积分；其有界变换是正规有界算子 $\int z(1+|z|^2)^{-1/2}dP(z)$，由该变换恢复 $u$ 及其谱投影。Borel 投影上的相等也保证普遍可测投影相等，因为对每个向量的有限正标量测度，普遍可测集合可由内外两个 Borel 集夹住，且两者之差测度为零，再用极化。

若某个 $\lambda$ 有投影为零的开邻域，则取 $(\lambda-z)^{-1}$ 在其补集上的有界谱积分，得到预解式。若每个邻域的投影均非零，取该小球投影的像中的单位向量 $x$，即有 $\|(u-\lambda)x\|$ 不超过球半径，故 $\lambda$ 在谱中。于是谱等于投影值测度的闭支撑。在所加条件下该闭支撑正是 $S$；反过来谱等于 $S$ 自然给出该条件。由谱积分唯一恢复 $u$，故确为双射。

---

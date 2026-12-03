## 题面

\* 设 $k$ 是一个交换环，并设 g 是一个 $k$ 李代数，U 是其包络代数（参见 LIE, I, § 2）。假设 g 是一个 $k$ -自由模。

a) 证明对每个 $n \geqslant 0$ 存在一个单射 U-同态

$$
j _ {n}: \mathrm{U} \otimes_ {k} \Lambda^ {n} (\mathrm{g}) \rightarrow \mathrm{U} ^ {\otimes (n + 1)} \quad \text { such that } \quad j _ {n} (u \otimes (x _ {1} \wedge \dots \wedge x _ {n})) = \sum_ {\sigma \in \mathfrak {S} _ {n}} \varepsilon (\sigma), u \otimes x _ {\sigma (1)} \otimes \dots \otimes x _ {\sigma (n)}
$$

当 $u\in \mathbf{U},x_1,\dots ,x_n\in \mathfrak{g}$

因此我们定义一个次数为 0 的分次 U-同态 $j:U\otimes_{k}\Lambda(g)\to B(U,k)$ ，其中 $B(U,k)$ 是左 U-模 $k$ 的标准分解（ $k$ 的 U-模结构由自然同态 $U\to k$ 导出）。证明 $U\otimes_{k}\Lambda(g)$ 通过 $j$ 等同于 $B(U,k)$ 的一个子复形，其微分由下述公式给出：

$$
\begin{array}{l} d (u \otimes (x _ {1} \wedge \dots \wedge x _ {n})) = \sum_ {1 \leqslant i \leqslant n} (- 1) ^ {i + 1} u x _ {i} \otimes (x _ {1} \wedge \dots \wedge \hat {x} _ {i} \wedge \dots \wedge x _ {n}) \\ + \sum_ {1 \leqslant i <   j \leqslant n} (- 1) ^ {i + j} u \otimes ([ x _ {i}, x _ {j} ] \wedge x _ {1} \wedge \dots \wedge \hat {x} _ {i} \wedge \dots \wedge \hat {x} _ {j} \wedge \dots \wedge x _ {n}) \quad \text { pour } \quad u \in U, x _ {1},..., x _ {n} \in g. \end{array}
$$

（字母上方的符号表示该字母应被省略）。我们用 V(g) 表示如此定义的 U-复形。b) 证明 V(g) 定义了 U-模 k 的一个自由分解（令 $(\mathrm{U}_{n})_{n\geqslant0}$ 为 U 的自然滤过， $F_{r}V(g)$ 为 V(g) 的由元素 $u_{p}\otimes x_{q}$ （当 $u_{p}\in U_{p}, x_{q}\in\Lambda^{q}(g), p+q\leqslant r$ ）生成的子 k-模。证明 $F_{r}V(g)$ 是 V(g) 的一个子复形，并且复形 $\bigoplus_{r\geqslant0}F_{r}V(g)/F_{r-1}V(g)$

同构于复形 $\mathbf{S}(\mathfrak{g})\otimes\symbf{\Lambda}(\mathfrak{g})$ （在 X，第 151 页中定义）。\*

## 解答

a) 交替和由外积的泛性质定义。选 $\mathfrak g$ 的有序 $k$-基，PBW 定理把它嵌入 $U$ 的一个 $k$-基。对任一递增的 $n$ 个基向量，交替和有一个唯一递增的张量项，系数为 $1$，而不同外单项式的这些项互异。投影到这些张量坐标给出左逆，故 $j_n$ 单射。

bar 微分的最后面在各 $x_i$ 上用增广，故为零。第一面按哪个 $x_i$ 处于首位分组，移它到首位的符号为 $(-1)^{i-1}$，得第一和式。其余各面把某一相邻对相乘。对每一对 $i<j$，合并两个相反相对次序的排列，产生 $x_ix_j-x_jx_i=[x_i,x_j]$。把该对先移到首位的符号为 $(-1)^{i+j-3}$，在首个内部乘法面多给 $-1$；把该乘积项在剩余张量中的位置换开得到全反对称和。因此系数为 $(-1)^{i+j}$，给出第二和式。由此像确为子复形。

b) 第一和式提高 PBW 过滤至多一次并降低外次数一次；第二和式保持 PBW 过滤并降低外次数一次。故 $F_r$ 是子复形，第二项在伴随分次消失，第一项在 PBW 识别下由对称代数乘各 $x_i$ 给出。伴随分次于是是 $\mathbf S(\mathfrak g)\otimes\Lambda(\mathfrak g)$ 的 Koszul 复形。对有限组基变量，它是单变量增广复形的张量积，每个单变量复形在底层 $k$-模上分裂正合；无限组时取有限组的滤过并。于是伴随分次仅有权重零的增广同调 $k$。对增广复形的一个循环，先在其最高非零过滤商中取边界原像并减去边界，使过滤严格下降，有限次到零。故原增广复形正合。各 $U\otimes_k\Lambda^n(\mathfrak g)$ 为自由左 $U$-模，得到所求自由分解。

---

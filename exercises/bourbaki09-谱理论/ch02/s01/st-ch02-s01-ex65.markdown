## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 G 是紧的，并配备其规范化 Haar 测度 $\mu$。设 $f: G \to G$ 为一个连续且满射的同态。

**a)** 我们有 $f(\mu) = \mu$。

**b)** 映射 $f$ 是 $\mu$-遍历的（参看 I，第 190 页，练习 16）当且仅当不存在 G 的特征标 $\chi \neq e_{\widehat{\mathrm{G}}}$ 与整数 $n \geqslant 1$ 使得 $\chi \circ f^n = \chi$。

**c)** 设 $d \geqslant 1$ 为整数，a 为一个 $(d, d)$ 型的、行列式为 1 的整系数矩阵。映射 $f_{a} \colon T^{d} \to T^{d}$（由 $f_{a}(x) = ax$ 对所有 $x \in T^{d}$ 定义）关于 $T^{d}$ 上的规范化 Haar 测度是遍历的，当且仅当矩阵 a 在 $\mathcal{L}(\mathbf{C}^{n})$ 中的谱不含单位根。

## 解答

**a)** 对每个 $g\in G$ 取 $h\in G$ 使 $f(h)=g$。由 $\mu$ 的平移不变性，$f_*\mu$ 在 $g$ 的平移下不变，且总质量为 $1$，故由 Haar 测度唯一性 $f_*\mu=\mu$。

**b)** $Uu=u\circ f$ 是 $L^2(G,\mu)$ 的等距算子。映射 $\sigma(\chi)=\chi\circ f$ 因 $f$ 满射而为单射。特征标构成正交归一基，$U$ 在此基上由 $\sigma$ 给出。因此若 $u=Uu$，其系数满足 $\widehat u(\sigma(\chi))=\widehat u(\chi)$。任何非平凡特征标若有非零系数，平方可和性就迫使其向前轨道有限，继而由 $\sigma$ 的单射性得 $\sigma^n(\chi)=\chi$。反之，非平凡有限轨道上的特征标之和是非恒定的不变函数。遍历性等价于 $L^2$ 的不变函数皆为常数，因为不变集合的示性函数不变，而非恒定不变函数的实部或虚部具有测度介于 $0$ 与 $1$ 之间的水平集。

**c)** 对 $\chi_m(x)=e^{2\pi i m\cdot x}$，有 $\sigma(\chi_m)=\chi_{a^{\mathsf t}m}$。存在 $m\in\mathbf Z^d\setminus\{0\}$ 满足 $(a^{\mathsf t})^n m=m$，当且仅当 $(a^{\mathsf t})^n-I$ 奇异：整系数矩阵奇异时，先在 $\mathbf Q$ 上取非零核向量，再清去分母。某个这样的矩阵奇异，当且仅当 $a$ 的某个特征值是单位根。

---

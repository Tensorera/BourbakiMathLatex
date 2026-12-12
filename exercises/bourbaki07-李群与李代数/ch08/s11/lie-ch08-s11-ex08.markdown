## 题面

**第 8 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

半单李代数具有 $\mathfrak{sl}_2$ 三元组当且仅当它 $\neq 0$ 且具有 Borel 子代数。

## 解答

若照题面只要求任意 $\mathfrak{sl}_2$ 三元组，命题为假。例取
$$
\mathfrak g=\mathfrak{sl}_2(\mathbb R)\times\mathfrak{so}_3(\mathbb R).
$$
第一因子提供三元组，而紧的第二因子各向异性（其伴随算子为斜对称矩阵，幂零只可能是零）。直积的抛物子代数和 Borel 子代数逐因子分解（§3 第 11 题），故第二因子无 Borel 时直积也没有 Borel。

正确的等价命题是：非零半单李代数有 Borel 当且仅当有主 $\mathfrak{sl}_2$ 三元组。若有主三元组，其 $x$ 有唯一的几何 Borel（第 7 题），由 Galois 稳定性下降到 $k$。反过来，若有 Borel，令 $\mathfrak n$ 为其幂零根基。扩到代数闭包后，按命题 10，具有全部简单根非零分量的元素组成 $\mathfrak n_{\bar k}$ 中的非空开集。由于 $k$ 无限，$\mathfrak n(k)$ 在该扩域空间 Zariski 稠密，故可选 $k$-有理主幂零元。非零半单性保证该元非零，再用 Jacobson–Morozov 定理扩成三元组，由命题 7 它是主的。

---

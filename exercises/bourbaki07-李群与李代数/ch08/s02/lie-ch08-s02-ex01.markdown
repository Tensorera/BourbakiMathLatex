## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $\mathfrak{g}$ 是一个 3 维单李代数，且 $\varPhi$ 是其 Killing 型（参见~§1，习题 15、16、17）。

**a)** 元素 $x \in g$ 是正则元当且仅当 $\Phi(x, x) \neq 0$。令 $h_x = kx$ 为由此类元素生成的嘉当子代数。证明 $h_x$ 是分裂的当且仅当 $2\Phi(x, x)$ 是 k 中的平方。

**b)** 证明

$\mathfrak{g}$ 可分裂 $\Longleftrightarrow \mathfrak{g}$ 同构于 $\mathfrak{sl}(2,k)$ 。

## 解答

**a)** 本书的正则性以 $\operatorname{ad}x$ 的零特征根的代数重数最小为准（第 VII 章 §2 定义 2）。由 §1 习题 16，其特征多项式为 $T(T^2-\Phi(x,x)/2)$。非退化型确有非零二次值，故秩为一，正则当且仅当 $\Phi(x,x)\ne0$；此时零特征空间正是 $kx$，故为 Cartan。三个特征根互异，$\operatorname{ad}x$ 在 $k$ 可对角化当且仅当 $\Phi(x,x)/2$ 是平方，等价于 $2\Phi(x,x)$ 是平方。

**b)** 若有分裂 Cartan，取其正则生成元 $x$ 并取一个非零特征值的根向量 $v$。由于 $\operatorname{ad}x$ 斜自伴且特征值非零，$\Phi(v,v)=0$，由 §1 习题 16(b) 得分裂 $\mathfrak{sl}_2$。反向取其标准对角 Cartan。

---

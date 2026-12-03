## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

对每个整数 $k \geqslant 0$ ，我们用 $b_k$ 表示集合 $\{1, \ldots, k\}$ 上等价关系的个数。

对每个 $\lambda > 0$ ，我们用 $\varpi_{\lambda}$ 表示参数为 $\lambda$ 的泊松测度（在 $\mathbf{R}$ 上）（参见 II 第 282 页习题 41），即总质量为 1 、支撑在 $\mathbf{N}$ 上且满足 $\varpi_{\lambda}(j) = e^{-\lambda} \lambda^{j} / j!$ （对所有 $j \in \mathbf{N}$ ）的测度。

**a)** 关系式

$$
b _ {k + 1} = \sum_ {j = 0} ^ {k} {\binom {k} {j}} b _ {j}
$$

对每个整数 $k \in N$ 成立。

**b)** 对任意函数 $f: N \to C$ （使函数 $x \mapsto xf(x)$ 是 $\varpi$ -可积的），我们有

$$
\int_ {\mathbf {R}} x f (x) d \varpi_ {\lambda} (x) = \lambda \int_ {\mathbf {R}} f (x + 1) d \varpi_ {\lambda} (x)
$$

（“陈氏公式”）。

此外，若 $\mu$ 是 R 上满足这一性质的有界测度，则存在 $c \in R$ 使 $\mu = c\varpi_{\lambda}$ 。

**c)** 对每个 $k \in \mathbf{N}$ ，函数 $x \mapsto x^k$ 是 $\varpi_1$ -可积的，且我们有

$$
\varpi_ {1} (x \mapsto x ^ {k}) = b _ {k}.
$$

此外，测度 $\varpi_{1}$ 是 R 上满足这些等式的唯一正测度。

**d)** 对每个整数 $k \geqslant 0$ ，我们有

$$
b _ {k} = \frac {1}{e} \sum_ {j \geqslant 0} \frac {j ^ {n}}{j !}
$$

（“多宾斯基公式”）以及

$$
b _ {k} = \frac {2 k !}{e \pi} \mathcal {I} \left(\int_ {0} ^ {\pi} e ^ {e ^ {e ^ {i t}}} \sin (k t) d t\right)
$$

（“切萨罗公式”）。

**e)** 对每个整数 $n \geqslant 1$ ，我们用 $\mu_{n}$ 表示 R 上的正测度，它是对称群 $S_{n}$ 的规范化哈尔测度在映射 $f_{n}$ （从 $S_{n}$ 到 R）下的像，该映射把 $\sigma \in S_{n}$ 映为 $\sigma$ 的不动点个数。设 $k \in N$ 。对每个整数 $n \geqslant k$ ，我们有

$$
\mu_ {n} (x \mapsto x ^ {k}) = b _ {k}.
$$

**f)** 序列 $(\mu_{n})$ 当 $n \to +\infty$ 时弱收敛于泊松测度 $\varpi_{1}$ 。

## 解答

**(a)** 按与 $k+1$ 不同类的元素个数 $j$ 分类。其集合有 $\binom{k}{j}$ 种选法，其上有 $b_j$ 种划分，补集是含 $k+1$ 的单个类。相加即得递推。

**(b)** 逐项用 $j\lambda^j/j!=\lambda\,\lambda^{j-1}/(j-1)!$（$j\ge1$）并平移指标，即得所述恒等式，绝对可积性也由此传递。若 $\mu$ 支撑在 $\mathbb N$，在每个单点上测试即得 $j\mu(\{j\})=\lambda\mu(\{j-1\})$，故 $\mu=c\varpi_\lambda$。若不预设支撑，则公式应理解为对 $\mathbb R$ 上的紧支撑连续函数也成立。在此自然解释下，测度等式 $x\,d\mu=\lambda\,d(\tau_1\mu)$ 成立，其中 $\tau_1\mu$ 为平移 $1$ 的像，故 $|x|$ 关于 $|\mu|$ 可积。代入 $e^{itx}$ 后，特征函数 $\phi$ 满足 $\phi'(t)=i\lambda e^{it}\phi(t)$。由常微分方程，$\phi(t)=\phi(0)e^{\lambda(e^{it}-1)}$。特征函数的唯一性给出同一结论，$c=\mu(\mathbb R)$。若只给 $f:\mathbb N\to\mathbb C$ 而未规定 $\mu$ 的支撑，$\mathbb R$ 上的积分本身未定义。

**(c)** 泊松测度有有限的指数矩，故各次幂可积。对 $f(x)=x^k$ 用 (b) 且取 $\lambda=1$，得到同 (a) 的矩递推，初值 $1$，故矩为 $b_k$。又 $b_{2n}\le(2n)!\int e^x\,d\varpi_1(x)$，故 $b_{2n}^{-1/(2n)}$ 至少是某正常数乘 $1/(2n)$。Carleman 条件成立，且无限支撑使矩形式分离，由第 25 题得唯一性。

**(d)** 用泊松原子概率计算第 $k$ 次矩，得 $b_k=e^{-1}\sum_{j\ge0} j^k/j!$。进一步
$$
\exp(e^z)=e\sum_{m\ge0}\frac{b_m}{m!}z^m .
$$
在单位圆上取虚部，逐项积分并利用 $\sin(mt)$ 在 $[0,\pi]$ 的正交性，得准确的 Cesàro 公式
$$
b_k=\frac{2k!}{e\pi}\operatorname{Im}\int_0^\pi \exp(e^{it})\sin(kt)\,dt,\qquad k\ge1.
$$
$k=0$ 时右端为零，须另取 $b_0=1$；题面 Dobiński 公式的幂指数应为 $k$，Cesàro 公式中的指数函数如上。

**(e)** 给定置换，其不动点数的 $k$ 次幂计数从 $\{1,\ldots,k\}$ 到其不动点集的所有映射。按映射的纤维划分分类。若划分有 $r$ 个类，为它们选择互异像有 $n!/(n-r)!$ 种方式；所选 $r$ 个点全是不动点的概率为 $(n-r)!/n!$。所以每个划分的期望贡献为一，和即 $b_k$。

**(f)** 取恰有 $r$ 个不动点的事件。先选 $r$ 个固定点，其余 $n-r$ 个必须错排，由容斥得概率
$$
\frac{1}{r!}\sum_{j=0}^{n-r}\frac{(-1)^j}{j!}.
$$
对每个固定 $r$，它收敛到 $e^{-1}/r!$。极限原子质量之和为一，所以先在任意前有限个原子上求极限、再令其补集的极限质量趋于零，得到对每个有界连续函数的积分收敛。

---

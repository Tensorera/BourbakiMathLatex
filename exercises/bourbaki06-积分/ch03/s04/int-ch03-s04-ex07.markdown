## 题面

采用习题 6 的记号，并假设该习题的条件成立。试证：对每个函数 $f \in \mathcal{C}(\mathrm{X};\mathbf{C})$ ，

$$
\int f d \mu = \lim _ {\mathrm{J}} \int f (x _ {\mathrm{J}}, x _ {\mathrm{L} - \mathrm{J}}) d \mu_ {\mathrm{J}} (x _ {\mathrm{J}}),
$$

其中极限是关于 L 的有限子集组成的有向集取的，且 $x_{J}$ 表示 $\Pr_{J}(x)$ （对每个 $x \in X$ 及每个 $J \subset L$ ）；类似地，

$$
f (x) = \lim _ {\mathrm{J}} \int f (x _ {\mathrm{J}}, x _ {\mathrm{L} - \mathrm{J}}) d \mu_ {\mathrm{L} - \mathrm{J}} (x _ {\mathrm{L} - \mathrm{J}})
$$

对每个 $x \in X$ 成立，只要诸测度 $\mu_{\lambda} (\lambda \in L)$ 都具有总质量 1 （这里，对每个子集 $K$ ⊂ $L$ ，$\mu_{K}$ 表示测度子族 $(\mu_{\lambda})_{\lambda \in K}$ 的乘积）。

## 解答

任取基点 $x$。令 $g_J$ 为把 $f$ 的非 $J$ 坐标固定为 $x_{L\setminus J}$ 后的柱函数，则 $g_J\to f$ 一致（先一致近似于某个有限坐标柱，固定足够多坐标后该近似柱根本不变）。由习题 6，$\mu(g_J)$ 为题中第一项积分乘尾部质量 $\prod_{\lambda\notin J}m_\lambda$。对充分大的 $J$ 该因子趋 $1$，由非零标量乘积正是整体尾积与有限部分积之比。故题中第一项积分趋 $\mu(f)$；也可用统一有界的 $\|\mu_J\|$ 控制乘回尾质量引入的误差。

若所有质量为 $1$，任意子族的乘积仍有定义、质量为 $1$，且其范数统一有界：各 $\|\mu_\lambda\|\ge1$，各部分乘积不超过全体乘积。对给定 $x$，当 $J$ 足够大，改变非 $J$ 坐标时 $f$ 与 $f(x)$ 的差一致小（同样用固定有限柱近似）。以尾部测度积分此差，用刚才的范数一致界，而常数项的积分恰为 $f(x)$，即得第二式。实际上误差对 $x$ 一致。

---

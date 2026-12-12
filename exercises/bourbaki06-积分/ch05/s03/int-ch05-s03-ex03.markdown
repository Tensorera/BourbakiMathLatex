## 题面

设 $\mathrm{T}, \mathrm{T}'$ 是两个局部紧空间，$\mu$ 是 $\mathrm{T}$ 上的一个正测度，$\mu'$ 是 $\mathrm{T}'$ 上的一个正测度。在乘积空间 $\mathrm{X} = \mathrm{T} \times \mathrm{T}'$ 上，置 $\lambda_t = \varepsilon_t \otimes \mu'$ 、$\lambda_{t'}' = \mu \otimes \varepsilon_{t'}$ （对 $t \in \mathrm{T}$ 、$t' \in \mathrm{T}'$ ）。映射 $t \mapsto \lambda_t$ （相应地，$t' \mapsto \lambda_{t'}'$ ）——$\mathrm{T}$ （相应地，$\mathrm{T}'$ ）到 $\mathcal{M}(\mathrm{X})$ 中的映射——是淡连续且 $\mu$ -适宜的（相应地，$\mu'$ -适宜的），且

$$
\nu = \mu \otimes \mu^ {\prime} = \int \lambda_ {t} d \mu (t) = \int \lambda_ {t ^ {\prime}} ^ {\prime} d \mu^ {\prime} (t ^ {\prime})
$$

（Ch. III, §4, No. 1；参见 §8）。取 T 为 R 的区间 [0,1]，取 $\mu$ 为 Lebesgue 测度，取 T′ 为赋以离散拓扑的区间 [0,1]，并取 $\mu'$ 为 T′ 上由每点质量 +1 定义的测度。设 $f$ 是 X 的“对角线”（由点 $(t,t)$ （其中 $t$ 取遍 [0,1]）组成之集）的特征函数。证明 $f$ 是上半连续的，且

$$
1 = \int^ {*} d \mu (t) \int^ {*} f (x) d \lambda_ {t} (x) <   \int^ {*} f (x) d \nu (x) = + \infty
$$

以及

$$
0 = \int^ {\bullet} f (x) d \nu (x) <   \int^ {\bullet} d \mu (t) \int^ {\bullet} f (x) d \lambda_ {t} (x) = 1.
$$

## 解答

一般地，对 \(g\in\mathcal K(T\times T')\)，函数 \(t\mapsto\int g(t,t')\,d\mu'(t')\) 连续且有紧支撑。确实，第二变量只需在支撑的紧投影内积分，并可由紧性把 \(t\) 变化造成的被积函数差一致控制。同理对第一变量积分也连续且有紧支撑。因此两核淡连续并标量本质可积，由命题 2(a) 各自适宜。对 \(g\) 的两次积分按积测度定义相等，给出两核的积分都是 \(\mu\otimes\mu'\)。

在题述具体例子中，\(X\) 是许多份通常区间 \(T\times\{t'\}\) 的拓扑和。对角集 \(D\) 与每一份的交是闭单点，故 \(D\) 闭，\(f=1_D\) 上半连续。每个紧集只交有限份区间，且其中的对角点在 Lebesgue 测度下是零测的，因此 \(\nu^\bullet(f)=0\)。若开集 \(U\supset D\)，其在每一份的截面含相应对角点的一个开邻域，Lebesgue 测度严格正。对不可数个严格正的数求和必无穷，故 \(\nu(U)=\infty\)，由此 \(\nu^*(f)=\infty\)。

另一方面，\(\lambda_t\) 在 \(\{t\}\times T'\) 放置逐点质量 \(1\)，只在一个点 \((t,t)\) 与 \(D\) 相交。所以内层的普通和本质积分都为 \(1\)。外层的两个积分也均为 \(1\)，即得两组不等式。

---

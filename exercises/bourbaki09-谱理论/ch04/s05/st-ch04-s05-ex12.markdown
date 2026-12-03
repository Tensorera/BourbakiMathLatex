## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们在 $\mathbf{R}$ 上配备勒贝格测度。设 E 为 $\mathrm{L}^2 (\mathbf{R})$ 中由那些 $f\in \mathrm{L}^2 (\mathbf{R})$ （满足 $f(-x) = f(x)$ ，对几乎所有 $x\in \mathbf{R}$ ）组成的闭子空间。设 $\mathcal{D}_{+}(\mathbf{R})$ 为 $\mathbf{R}$ 上满足 $f(x) = f(-x)$ 对所有 $x\in \mathbf{R}$ 成立的测试函数组成的空间。我们把 $\mathcal{D}_{+}(\mathbf{R})$ 与 E 的一个子空间等同起来。我们用 $\mathcal{F}\in \mathcal{L}(\mathrm{E})$ 表示由 $\mathrm{L}^2 (\mathbf{R})$ 的傅里叶变换通过过渡到子空间而导出的 E 的自同态。

**a)** 对每个 $f \in \mathcal{D}_{+}(\mathbf{R})$ ，我们有 $\mathcal{F}(f) + \mathcal{F}^{*}(f) \in \mathcal{D}_{+}(\mathbf{R})$ 。

**b)** 设 u 为 E 上以 $\mathcal{D}_{+}(\mathbf{R})$ 为定义域、由 $u(f) = \mathcal{F}(f) + \mathcal{F}^{*}(f)$ （对 $f \in \mathcal{D}_{+}(\mathbf{R})$ ）定义的部分算子。算子 u 本质自伴。

**c)** 我们有 $\operatorname{dom}(u^{2})=\{0\}$ （利用 II 第 273 页习题 28。）

## 解答

**a)** 印本的断言不成立。由 Plancherel 傅里叶变换的平方是反射 $f(x)\mapsto f(-x)$，可知在偶子空间 $E$ 上 $\mathcal F^*=\mathcal F$，且 $\mathcal F(f)+\mathcal F^*(f)=2\mathcal F(f)$。对紧支撑的光滑 $f$，其傅里叶变换沿相同积分延拓为整函数，实轴上确为偶的 Schwartz 函数。若又有紧支撑，整函数便在实轴某区间为零，故恒为零，Plancherel 定理给出 $f=0$。所以 a) 对非零测试函数应得 $2\mathcal F(f)\notin\mathcal D_+(\mathbb R)$；若将值域读为偶 Schwartz 空间则成立。

**b)** $\mathcal D_+(\mathbb R)$ 稠密于 $E$，因为可先用紧支撑光滑函数逼近，再做偶对称化。$2\mathcal F$ 是 $E$ 上有界自伴算子，$u$ 是它在这个稠密定义域上的限制，故闭包正是 $2\mathcal F$，从而本质自伴。

**c)** $f\in\operatorname{dom}u^2$ 正是说 $f$ 与 $uf=2\mathcal F(f)$ 都属于 $\mathcal D_+$。由 a) 的分析只有 $f=0$。

---

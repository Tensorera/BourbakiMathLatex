## 题面

**第 11 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是李代数，r 是其根基。

**a)** 设 $\mathfrak{s}$ 是 $\mathfrak{g}$ 的 Levi 子代数，$\mathfrak{k}$ 是 $\mathfrak{s}$ 的嘉当子代数。证明 $\mathfrak{k}$ 含于一个嘉当子代数 $\mathfrak{h}$ （$\mathfrak{g}$ 中的），后者是 $\mathfrak{k}$ 与 $\mathfrak{r}$ 的一个子代数之和。（利用 §2 定理 2、命题 10 及定理 1 的推论 2。）

**b)** 设 $\mathfrak{h}'$ 是 $\mathfrak{g}$ 的嘉当子代数。证明存在 Levi 子代数 $\mathfrak{s}'$ （$\mathfrak{g}$ 的），使得 $\mathfrak{h}'$ 是 $\mathfrak{s}'$ 的一个嘉当子代数与 $\mathfrak{r}$ 的一个子代数之和。（子代数 $\mathfrak{s}, \mathfrak{k}, \mathfrak{h}$ （$a$ ) 中的）可以选得使 $\mathfrak{h} + \mathfrak{r} = \mathfrak{h}' + \mathfrak{r}$ 。置 $\mathfrak{a} = \mathfrak{h} + \mathfrak{r}$ ，它是可解的。由定理 3，存在 $x \in \mathcal{C}^{\infty}(\mathfrak{a})$ 使得 $e^{\mathrm{ad}_{\mathfrak{a}}x}\mathfrak{h} = \mathfrak{h}'$ 。于是 $e^{\mathrm{ad}_{\mathfrak{g}}x}$ 是 $\mathfrak{g}$ 的特殊自同构，它把 $\mathfrak{s}$ 变为所需的 Levi 子代数。）

**c)** 设 $\mathfrak{s}$ 是 $\mathfrak{g}$ 的 Levi 子代数。设 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的嘉当子代数，它是嘉当子代数 $\mathfrak{k}$ （$\mathfrak{s}$ 的）与子代数 $\mathfrak{l}$ （$\mathfrak{r}$ 的）之和。设 $\mathfrak{c}$ 是 $\mathfrak{k}$ 在 $\mathfrak{r}$ 中的交换子。证明 $\mathfrak{l}$ 是 $\mathfrak{c}$ 的嘉当子代数。（对 $x \in \mathfrak{k}$ ，$\operatorname{ad}_{\mathfrak{g}} x$ 半单，而 $\operatorname{ad}_{\mathfrak{h}} x$ 幂零，故 $[\mathfrak{k}, \mathfrak{h}] = 0$ 。若 $y \in \mathfrak{c}$ 使得 $[y, \mathfrak{l}] \subset \mathfrak{l}$ ，则 $[y, \mathfrak{h}] \subset \mathfrak{h}$ ，故 $y \in \mathfrak{h} \cap \mathfrak{r} = \mathfrak{l}$ 。）

**d)** 设 $\mathfrak{s}$ 是 $\mathfrak{g}$ 的 Levi 子代数，$\mathfrak{k}$ 是 $\mathfrak{s}$ 的嘉当子代数，$\mathfrak{c}$ 是 $\mathfrak{k}$ 在 $\mathfrak{r}$ 中的交换子，$\mathfrak{l}$ 是 $\mathfrak{c}$ 的嘉当子代数。则 $\mathfrak{h} = \mathfrak{k} + \mathfrak{l}$ 是 $\mathfrak{g}$ 的嘉当子代数。（设 $x = y + z$ （ $y \in \mathfrak{s}, z \in \mathfrak{r}$ ）是正规化子 $\mathfrak{u}$ （$\mathfrak{h}$ 在 $\mathfrak{g}$ 中的）的元素。证明 $[y, \mathfrak{k}] \subset \mathfrak{k}$ ，故 $y \in \mathfrak{k}$ 且 $z \in \mathfrak{u}$ 。再证明 $[z, \mathfrak{k}] \subset \mathfrak{h} \cap \mathfrak{r} \subset \mathfrak{c}$ ，故 $[\mathfrak{k}, [\mathfrak{k}, z]] = 0$ ，从而 $[\mathfrak{k}, z] = 0$ 且 $z \in \mathfrak{c}$ 。最后，$[z, \mathfrak{l}] \subset \mathfrak{l}$ ，故 $z \in \mathfrak{l}$ 且 $x \in \mathfrak{h}$ 。）

**e)** 设 $\mathfrak{s},\mathfrak{k},\mathfrak{c}$ 如 $d$ ) 中所示，$\mathfrak{q}=[\mathfrak{g},\mathfrak{r}]$ 是 $\mathfrak{g}$ 的幂零根基。设 $x\in\mathfrak{q}$ ，$u$ 是特殊自同构 $e^{\mathrm{ad}x}$ 。若 $u(\mathfrak{k})\subset\mathfrak{k}+\mathfrak{c}$ ，则 $x\in\mathfrak{c}$ 。（考察 $\rho$ ，即 $\mathfrak{s}$ 在 $\mathfrak{q}$ 上的伴随表示，设 $\mathfrak{q}_{i}$ 是 $\mathcal{C}^{i+1}\mathfrak{q}$ 在 $\mathcal{C}^{i}\mathfrak{q}$ 中的在 $\rho$ 下稳定的补；设 $\rho_{i}$ 是 $\rho$ 的由 $\mathfrak{q}_{i}$ 定义的子表示。设 $\sigma_{i}=\rho_{i}|\mathfrak{k}$ 。设 $\mathfrak{q}_{i}^{\prime}$ 是 $\mathfrak{k}$ 在 $\mathfrak{q}_{i}$ 中的交换子，$\mathfrak{q}_{i}^{\prime\prime}$ 是 $\mathfrak{q}_{i}^{\prime}$ 在 $\mathfrak{q}_{i}$ 中的在 $\sigma_{i}$ 下稳定的补。设 $x=x_{1}^{\prime}+x_{1}^{\prime\prime}+\cdots+x_{n}^{\prime}+x_{n}^{\prime\prime}$ ，其中 $x_{i}^{\prime}\in\mathfrak{q}_{i}^{\prime},x_{i}^{\prime\prime}\in\mathfrak{q}_{i}^{\prime\prime}$ 。用反证法，设诸 $x_{i}^{\prime\prime}$ 不全为零，例如 $x_{1}^{\prime\prime}=\cdots=x_{p-1}^{\prime\prime}=0$ ，$x_{p}^{\prime\prime}\neq0$ 。若 $h\in\mathfrak{k}$ ，则 $u(h)=h+[x_{p}^{\prime\prime},h]+y$ ，其中 $y\in\mathcal{C}^{p+1}\mathfrak{q}$ 。由于 $u(h)\in\mathfrak{k}+\mathfrak{c}$ ，这给出 $[x_{p}^{\prime\prime},h]+y\in\mathfrak{q}_{p}^{\prime}+\mathfrak{q}_{p+1}^{\prime}+\cdots+\mathfrak{q}_{n}^{\prime}$ ，从而 $[h,x_{p}^{\prime\prime}]\in\mathfrak{q}_{p}^{\prime}$ ，故 $[h,x_{p}^{\prime\prime}]=0$ 。于是 $x_{p}^{\prime\prime}=0$ ，矛盾。）

$f$ ) 设 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的嘉当子代数。则 $\mathfrak{h}$ 可以唯一地表示为 $\mathfrak{h} \cap \mathfrak{r}$ 与 $\mathfrak{g}$ 的某个 Levi 子代数的嘉当子代数之和。（关于唯一性，利用 $e$ ) 及第一章 §6 第 8 节定理 5。）所述 Levi 子代数一般并不唯一。

$g$ ) 设 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的嘉当子代数，并设 $\mathfrak{t} = \mathfrak{g}^0 (\mathfrak{h} \cap \mathfrak{r})$ 。则 $\mathfrak{h}$ 是 $\mathfrak{t}$ 的嘉当子代数。我们有 $\mathfrak{g} = \mathfrak{t} + \mathfrak{r}$ （对 $\mathfrak{h} \cap \mathfrak{r}$ 在 $\mathfrak{g}$ 上的伴随表示用 Fitting 分解）。代数 $\mathfrak{t} \cap \mathfrak{r}$ 是 $\mathfrak{t}$ 的根基且幂零（利用 §2 习题 5）。

**h)** 假设 k 代数闭。设 h 是 g 的嘉当子代数。存在 g 的 Levi 子代数 s，使得对一切 $\lambda \in h^{*}$ ，

$$
\mathfrak {g} ^ {\lambda} (\mathfrak {h}) = \left(\mathfrak {g} ^ {\lambda} (\mathfrak {h}) \cap \mathfrak {s}\right) + \left(\mathfrak {g} ^ {\lambda} (\mathfrak {h}) \cap \mathfrak {r}\right).
$$

（沿用 g) 的记号，把 t 的一个满足 $\mathfrak{h} = (\mathfrak{h} \cap \mathfrak{s}) + (\mathfrak{h} \cap \mathfrak{r})$ 的 Levi 子代数取作 s；由 b) 它存在。）$^{7}$

## 解答

---

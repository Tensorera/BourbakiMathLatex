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

记 $\pi:\mathfrak g\to\mathfrak g/\mathfrak r$。

**(a)** $\mathfrak k$ 交换且其元素在 $\mathfrak s$ 中伴随半单。有限维半单李代数的表示保持元素的半单性（第一章 §6 关于 Jordan 分解的命题），故 $\mathfrak k$ 在 $\mathfrak g$ 上也由半单伴随算子作用。由 §2 命题 10，取其中心化子的 Cartan 子代数即得包含 $\mathfrak k$ 的 $\mathfrak g$ 的 Cartan 子代数 $\mathfrak h$。其商像是 Cartan 子代数且包含 Cartan 子代数 $\pi(\mathfrak k)$，两者维数相同，故相等。因此 $\mathfrak h=\mathfrak k+(\mathfrak h\cap\mathfrak r)$。

**(b)** 任选 Levi 子代数 $\mathfrak s$，令 $\mathfrak k$ 是 $\pi(\mathfrak h')$ 在 $\mathfrak s$ 的逆像，并用（a）构造 $\mathfrak h$。令 $L=\mathfrak h+\mathfrak r=\mathfrak h'+\mathfrak r$，它是可解代数，且两者仍为 $L$ 的 Cartan 子代数。本节定理 3 给出 $x\in\mathcal C^\infty L$ 使 $\exp(\operatorname{ad}_Lx)\mathfrak h=\mathfrak h'$。因为 $L/\mathfrak r$ 幂零，且 $\mathcal C^\infty L\subseteq[L,L]$，有 $x\in\mathfrak r\cap[\mathfrak g,\mathfrak g]$。故 $\exp(\operatorname{ad}_{\mathfrak g}x)$ 是特殊自同构，搬运 $\mathfrak s,\mathfrak k$ 即得所求分解。

**(c)** 对 $y\in\mathfrak k$，其在 $\mathfrak g$ 上的伴随半单，而在稳定子代数 $\mathfrak h$ 上幂零，故在 $\mathfrak h$ 上为零。因此 $\mathfrak l\subseteq\mathfrak c$。若 $z\in\mathfrak c$ 正规化 $\mathfrak l$，则它也正规化 $\mathfrak h=\mathfrak k+\mathfrak l$，故 $z\in\mathfrak h\cap\mathfrak r=\mathfrak l$。再用 $\mathfrak l$ 本身幂零，得它是 $\mathfrak c$ 的 Cartan 子代数。

**(d)** $[\mathfrak k,\mathfrak l]=0$，所以 $\mathfrak h=\mathfrak k+\mathfrak l$ 是幂零子代数。若 $y+z$（$y\in\mathfrak s,z\in\mathfrak r$）正规化它，则投影到 Levi 因子见 $y$ 正规化 $\mathfrak k$，故 $y\in\mathfrak k$。于是 $z$ 亦正规化 $\mathfrak h$，并有 $[\mathfrak k,z]\subseteq\mathfrak l\subseteq\mathfrak c$。因此对每个 $a\in\mathfrak k$，$(\operatorname{ad}a)^2z=0$，而 $\operatorname{ad}a$ 半单，故 $[a,z]=0$。于是 $z\in\mathfrak c$，且正规化 $\mathfrak l$，只能属于 $\mathfrak l$。所以 $\mathfrak h$ 自正规化。

**(e)** $\mathfrak q=[\mathfrak g,\mathfrak r]$ 幂零。其下中心列各项都是 $\mathfrak s$-模，取 Weyl 定理给出的逐次稳定补 $\mathfrak q_i$，使 $\mathcal C^i\mathfrak q=\mathfrak q_i\oplus\mathcal C^{i+1}\mathfrak q$。在每个 $\mathfrak q_i$ 中，$\mathfrak k$ 的作用由交换半单算子组成，故可分成公共零空间 $\mathfrak q_i'$ 和无公共零向量的稳定补 $\mathfrak q_i''$。把 $x$ 按此直和分解。若不是所有 $x_i''$ 都为零，取最小的 $p$ 使 $x_p''\ne0$。对 $h\in\mathfrak k$，有 $[x,h]\equiv[x_p'',h]\pmod{\mathcal C^{p+1}\mathfrak q}$，且 $[x,h]\in\mathcal C^p\mathfrak q$。再与 $x\in\mathfrak q$ 括号便落在 $\mathcal C^{p+1}\mathfrak q$。因此
$$
u(h)-h\equiv[x_p'',h]\pmod{\mathcal C^{p+1}\mathfrak q}.
$$
左侧在 $\mathfrak q$ 内且按假设在 $\mathfrak k+\mathfrak c$，故在 $\mathfrak c\cap\mathfrak q$。其第 $p$ 分量在 $\mathfrak q_p'$，而右侧的第 $p$ 分量在 $\mathfrak q_p''$，所以 $[x_p'',h]=0$ 对所有 $h$。这违背 $\mathfrak q_p''$ 的选择。故 $x$ 的各分量均中心化 $\mathfrak k$，即 $x\in\mathfrak c$。

**(f)** 存在性见（b）。若 $\mathfrak s_1,\mathfrak s_2$ 是两种分解的 Levi 子代数，$\mathfrak k_i=\mathfrak h\cap\mathfrak s_i$，则由 Levi–Malcev 定理，有 $u=\exp(\operatorname{ad}x)$（$x\in\mathfrak q$）将 $\mathfrak s_1$ 送至 $\mathfrak s_2$。它在商上为恒等，所以 $u(\mathfrak k_1)=\mathfrak k_2$，因为两者均是在 $\mathfrak s_2$ 中同一商子代数的唯一提升。另一方面，由（c），$\mathfrak h\subseteq\mathfrak k_1+Z_{\mathfrak r}(\mathfrak k_1)$。用（e）得 $x$ 中心化 $\mathfrak k_1$，故 $\mathfrak k_2=\mathfrak k_1$，这证明分解唯一。

Levi 子代数自身可以不同。例如令 $\mathfrak g=\mathfrak{sl}_2(k)\ltimes V$，其中 $V$ 是作为交换理想的伴随模副本，取对角 Cartan $\mathfrak k$ 与 $V$ 中对应的对角线 $\mathfrak l$。则 $\mathfrak h=\mathfrak k+\mathfrak l$ 为 Cartan 子代数。非零 $v\in\mathfrak l$ 的特殊自同构 $\exp(\operatorname{ad}v)$ 固定 $\mathfrak k$，但因 $v$ 不被整个 $\mathfrak{sl}_2$ 消去，它移动原 Levi 子代数。

**(g)** 置 $\mathfrak l=\mathfrak h\cap\mathfrak r$。因为 $\mathfrak h$ 幂零，有 $\mathfrak h\subseteq\mathfrak t=\mathfrak g^0(\mathfrak l)$，所以它在 $\mathfrak t$ 中仍自正规化，是 Cartan 子代数。取 $\mathfrak l$ 的作用在 $\pi$ 下诱导的广义零空间，由 §1 命题 9（iv），$\pi(\mathfrak t)=(\mathfrak g/\mathfrak r)^0(\mathfrak l)=\mathfrak g/\mathfrak r$，因为 $\mathfrak l\subseteq\mathfrak r$。故 $\mathfrak g=\mathfrak t+\mathfrak r$，且 $\mathfrak t$ 的根基 $\mathfrak r_t=\mathfrak t\cap\mathfrak r$，因其为可解理想而商半单。对 $\mathfrak t$ 应用 §2 第 5 题，得 $\mathfrak r_t=[\mathfrak t,\mathfrak r_t]+\mathfrak l$。第一项包含在 $\mathfrak t$ 的最大幂零理想内；对 $\mathfrak l$ 中的元素，由 $\mathfrak t$ 的定义，其在 $\mathfrak t$ 上的伴随也幂零。因这些元素已在根基内，它们同样属于此最大幂零理想（第一章 §5 的伴随判据）。故 $\mathfrak r_t$ 幂零。

**(h)** 按（b）在 $\mathfrak t$ 内取 Levi 子代数 $\mathfrak s$ 使 $\mathfrak h=\mathfrak k+\mathfrak l,\ \mathfrak k=\mathfrak h\cap\mathfrak s$。由（g），$\mathfrak s$ 也是 $\mathfrak g$ 的 Levi 子代数。若 $\lambda|_{\mathfrak l}\ne0$，则 $\mathfrak g^\lambda(\mathfrak h)$ 在商 $\mathfrak g/\mathfrak r$ 中的像为零，因为 $\mathfrak l$ 在商上作用为零。所以这一权空间在 $\mathfrak r$ 中。若 $\lambda|_{\mathfrak l}=0$，权空间已在 $\mathfrak t$ 内。由（c），$[\mathfrak k,\mathfrak l]=0$，而 $\mathfrak l$ 在 $\mathfrak t$ 上的每个算子都幂零。因此在 $\mathfrak t$ 上判定广义权 $\lambda$ 只须判定 $\mathfrak k$ 的广义权 $\lambda|_{\mathfrak k}$：加上与之交换的 $\mathfrak l$ 幂零作用不改变广义权条件。现在 $\mathfrak t=\mathfrak s\oplus\mathfrak r_t$ 是 $\mathfrak k$-模直和，按权取空间即给出要求的分解。

---

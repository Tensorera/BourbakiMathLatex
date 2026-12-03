## 题面

设 G 为群。称 G 具有 Powers 性质，如果对每个 $n \in N$ 以及 G = $G = \{e\}$ 的每个有限子集 F，存在 G 分成两个子集 A 与 B 的一个划分，以及 G 的元素的一个族 $(g_i)_{1 \leqslant i \leqslant n}$，使得

**(i)** 对一切 $g \in \mathrm{F}$，集合 A 与 gA 不相交；

**(ii)** 对任意两个不同的整数 $j$ 与 $k$（介于 1 与 $n$ 之间），集合 $g_{j}\mathrm{B}$ 与 $g_{k}\mathrm{B}$ 不相交。

设 G 为具有 Powers 性质的群。设 I 为约化 C*-代数 $\text{Stell}_{r}(\text{G})$（习题 25）的一个非零闭双边理想。设 $\pi: C[G] \to \text{Stell}_{r}(G)$ 为典范表示。

**a)** 存在一个族 $(\lambda_g)_{g\in \mathrm{G - }\{e\}}$，其值属于 $\mathbf{C}$，使得

$$
x = \sum_ {g \in \mathrm{G} - \{e \}} \lambda_ {g} \pi (g)
$$

是 $\operatorname{Stell}_{r}(\mathrm{G})$ 的一个厄米元素，且 $y = 1 + x$ 属于 I。

**b)** 设 $\varepsilon > 0$ 满足 $\varepsilon < 1$。存在 G = \{e\} 的一个有限子集 F 以及一个整数 $n \geqslant 1$，使得元素

$$
x ^ {\prime} = \sum_ {g \in \mathrm{F}} \lambda_ {g} \pi (g)
$$

满足 $\|x' - x\| < \varepsilon$ 与 $\|x'\| < \frac{\sqrt{n}}{2}(1 - \varepsilon)$。

**c)** 取 $G = A \cup B$ 与 $(g_{i})_{1 \leqslant i \leqslant n}$，它们对有限子集 F 与整数 n 满足 Powers 性质的条件。令

$$
y ^ {\prime} = \frac {1}{n} \sum_ {i = 1} ^ {n} \pi (g _ {i}) x ^ {\prime} \pi (g _ {i} ^ {- 1}).
$$

我们有 $\|y'\| < 1 - \varepsilon$。（设 $p_i$ 是 $\ell^{2}(\mathrm{G})$ 到 $\ell^{2}(g_{i}\mathrm{B})$ 上的正交投影；验证

$$
(1 - p _ {i}) \pi (g _ {i}) x ^ {\prime} \pi (g _ {i} ^ {- 1}) (1 - p _ {i}) = 0
$$

对 $1 \leqslant i \leqslant n$ 成立，并由此推出

$$
1 + y ^ {\prime} = 1 + \frac {1}{n} \sum_ {i = 1} ^ {n} p _ {i} \pi (g _ {i}) x ^ {\prime} \pi (g _ {i} ^ {- 1}) + \left(\frac {1}{n} \sum_ {i = 1} ^ {n} p _ {i} \pi (g _ {i}) x ^ {\prime} \pi (g _ {i} ^ {- 1}) (1 - p _ {i})\right) ^ {*},
$$

然后注意自同态 $p_{i}\pi(g_{i})x^{\prime}\pi(g_{i}^{-1})$ 具有两两正交的像，以此估计它们的范数。

**d)** 理想 I 包含元素

$$
1 + \frac {1}{n} \sum_ {i = 1} ^ {n} \pi (g _ {i}) x \pi (g _ {i} ^ {- 1}),
$$

并且这个元素可逆。由此推出，星代数 $\text{Stell}_{r}(\text{G})$ 除 $\{0\}$ 与 $\text{Stell}_{r}(\text{G})$ 外不含任何闭双边理想。

**e)** 设 G 为非交换自由群。则 G 具有 Powers 性质。

## 解答

记约化代数中的正忠实迹为 $\tau$。Powers 定义中的有限集取 $F\subset G\setminus\{e\}$。一般约化代数元的 Fourier 表示只能先理解为系数表示，不能无条件断言指定有限 Fourier 部分和在算子范数收敛。以下证明只需要可任选有限谱支撑的近似；这也足以证明全部关于理想的结论。

**a)** 取 $0\ne b\in I$。由迹忠实性，$y=b^*b/\tau(b^*b)$ 是 $I$ 中的正元且 $\tau(y)=1$。令 $x=y-1$，则 $x=x^*$、$\tau(x)=0$，其单位元处 Fourier 系数为零。若需要解释系数，可置 $\lambda_g=\tau(\pi(g)^*x)$，它们给出向量 $x\delta_e$ 在群基上的 $\ell^2$ 展开。

**b)** 群代数在约化代数中范数稠密。先用群多项式逼近 $x$，然后取厄米部分，再减去其迹乘单位。由于 $\tau(x)=0$ 且 $\|\tau\|=1$，可使所得厄米群多项式 $x'$ 满足 $\|x'-x\|<\varepsilon$，并且其支撑 $F$ 不含 $e$。再取整数 $n$ 充分大，使 $\|x'\|<\sqrt n(1-\varepsilon)/2$。

**c)** 设 $\ell^2(A)$ 的投影为 $P_A$。条件 (i) 说明 $P_A\pi(g)P_A=0$ 对 $g\in F$，故 $P_Ax'P_A=0$。设 $T_i=\pi(g_i)x'\pi(g_i^{-1})$，则 $(1-p_i)T_i(1-p_i)=0$，因为 $1-p_i$ 是到 $\ell^2(g_iA)$ 的投影。各 $T_i$ 自伴，故
$$
T_i=p_iT_i+\bigl(p_iT_i(1-p_i)\bigr)^* .
$$
由 (ii)，各 $p_i$ 的像正交。因此对单位向量 $\xi$，有 $\|\sum_i p_iT_i\xi\|^2=\sum_i\|p_iT_i\xi\|^2\le n\|x'\|^2$，对 $\sum_i p_iT_i(1-p_i)$ 同样成立。于是
$$
\|y'\|\le \frac{2}{\sqrt n}\|x'\|<1-\varepsilon .
$$

**d)** 题示元素是 $y=1+x$ 的酉共轭平均，故在 $I$ 中。其减去 $1$ 的范数至多 $\|y'\|+\|x-x'\|<1$，故由 Neumann 级数可逆。含可逆元的双边理想是全代数，得到简单性。特别，若要求 a)、b) 都按同一个 Fourier 展开的有限部分和字面实现，既已证明 $I$ 是全代数，可取 $y=1,x=x'=0$，所有系数为零；在简单性证明过程中只需上述一般范数近似。

**e)** 选自由基中两个生成元 $a_0,b_0$。把 $b_0$ 换为 $b=b_0a_0^m$、保留 $a=a_0$，仍是自由基。取 $m$ 大于 $F$ 中所有元素在原基下的词长，则 $F$ 不与 $\langle b\rangle$ 相交。对 $F$ 中每个 $f$，取共同的 $N$ 大于其在新基下的词长，则 $b^N f b^{-N}$ 约化后以 $b$ 开头、以 $b^{-1}$ 结尾，因为 $f$ 内有非 $b^{\pm1}$ 的字母。于是共同共轭后可假设每个 $f$ 都以 $a$ 开头、以 $a^{-1}$ 结尾（再以 $a$ 共轭）。对这一集合，令 $A$ 为以 $b$ 或 $b^{-1}$ 开头的约化词，$B$ 为其余词。对 $w\in A$，$fw$ 的拼接处无消去，且首字母为 $a$，故 $fA\cap A=\varnothing$。取 $g_i=b^i$。当 $w\in B$，$g_iw$ 的首个 $b$ 段恰长 $i$，故各 $g_iB$ 两两不交。最后通过共同共轭的逆将划分及各 $g_i$ 送回，即为原 $F$ 的所求构造。

---

## 题面

设 F 是 Banach 空间，u 是 Banach 空间 $\mathrm{L}_{\mathrm{F}}^{p}(\mathrm{T},\mu)$ 上的连续线性形式；用 q 表示 p 的共轭指数，用 E 表示 $\mu$-可积集上的数值阶梯函数所成的空间。对 $f \in L^{p}$ 与 $z \in F$，可写 $u(fz) = \langle z, m(f) \rangle$，其中 m 是 $L^{p}$ 到 $F'$ 中的连续线性映射，满足 $|m(f)| \leqslant \|u\| \cdot N_{p}(f)$。

**a)** 设 $(\mathrm{A}_i)_{1\leqslant i\leqslant n}$ 是由两两不交且非可忽略的 $\mu$-可积集组成的有限序列。试证

$$
\sum_ {i} \left(| \mathbf {m} (\varphi_ {\mathrm{A} _ {i}}) | ^ {q} / (\mu (\mathrm{A} _ {i})) ^ {q - 1}\right) \leqslant \| u \| ^ {q}.
$$

（对每个向量系统 $(\mathbf{a}_i)_{1\leqslant i\leqslant n}$（F 中的向量，满足 $|\mathbf{a}_i| = 1$），考虑线性形式 $(\xi_i)\mapsto u\big(\sum_i\xi_i\mathbf{a}_i\varphi_{\mathrm{A}_i}\big)$（$\mathbf{R}^n$ 上的），并对一个有限支集的测度应用第 V 章 §5，第 8 号定理 4。）由此推出：若 $\mathrm{A} = \bigcup_{i}\mathrm{A}_{i}$，则 $\sum_{i}|\mathbf{m}(\varphi_{\mathrm{A}_i})|\leqslant \| u\| (\mu (\mathrm{A}))^{1 / p}$（应用 Minkowski 不等式）。

**b)** 对每个正函数 $f \in \mathcal{E}$，令 $\nu(f) = \sup\left(\sum_{i} |\mathbf{m}(f\varphi_{\mathrm{A}_i})|\right)$，其中 $(\mathrm{A}_i)$

取遍由两两不交的 $\mu$-可积集组成的有限序列所成之集。试证 $\nu$ 是某个正测度在 $\mathcal{E}$ 上的限制——该正测度以 $\mu$ 为基（仍记作 $\nu$），定义在 T 上——使得 $|\mathbf{m}(f)| \leqslant \nu(f)$ 对每个正函数 $f \in \mathcal{E}$ 都成立（利用 $a$））。

**c)** 试证：若 F 可分，则存在 T 到 F' 中的映射 g，标量 μ-可测，使得 $u(\widetilde{\mathbf{f}})=\int\langle\mathbf{f},\mathbf{g}\rangle d\mu$ 对每个函数 $f\in L_{F}^{p}$ 都成立，且 $\|u\|=N_{q}(\mathbf{g})$。（为证最后的等式，用 §1 第 5 号命题 13 与 §1 习题 13。）d) 由 c) 推出：若 F 是自反可分 Banach 空间，则空间 $L_{F}^{p}$ 对 $1<p<+\infty$ 自反（应用 §1 第 5 号命题 12）。

## 解答

**a)** 对任意单位向量 $a_i$，限制 $u$ 到 $\sum_i\xi_i a_i\mathbf1_{A_i}$，该子空间的范数为测度权重 $\mu_i=\mu(A_i)$ 下的 $\ell^p$ 范数。有限维对偶给出
$$
\left(\sum_i|\langle a_i,m(\mathbf1_{A_i})\rangle|^q\mu_i^{1-q}\right)^{1/q}\le\|u\|.
$$
逐个近似赋范即得题式（$q=\infty$ 按最大值 $\max_i|m(\mathbf1_{A_i})|/\mu_i$ 解释）。再对乘积 $|m(\mathbf1_{A_i})|\mu_i^{-1/p}\cdot\mu_i^{1/p}$ 运用 Hölder 得第二个估计。

**b)** 细化分割不会降低变差和。对非负阶梯函数，用其水平集加细得到 $\nu(f)=\sum_j c_j\nu(\mathbf1_{B_j})$，其中 $f=\sum_jc_j\mathbf1_{B_j}$、$B_j$ 互不相交。再用共同加细可知 $\nu$ 是正线性的。对可积集 $A$，$\nu(\mathbf1_A)\le\|u\|\mu(A)^{1/p}$。若 $p<\infty$，此估计给有限测度片上的可数可加性及绝对连续性；限制到 $\mathcal K(T)$（用紧支集阶梯一致逼近）得到 Radon 测度，正则性及估计使其在所有可积集上与原定义一致。取包含整个支集的一片即见 $|m(f)|\le\nu(f)$。

**c)** 设 $p<\infty$。记 $h=d\nu/d\mu$。对非负阶梯函数 $a$，用 (a) 在其水平集的加细分割上估计 $\nu(a)\le\|u\|N_p(a)$，所以 $N_q(h)\le\|u\|$。对可分 $F$ 的可数稠密有理线性子空间，每个 $z$ 给出标量密度 $a_z$，且 $|a_z|\le\|z\|h$。除去一个局部零集后，全部有理线性关系和逐点界同时成立，故连续延拓得 $g(t)\in F'$，$\|g(t)\|\le h(t)$；例外处取零。稠密性给出标量可测性。代表式对向量阶梯函数由构造成立，Hölder 与阶梯稠密性推广到全空间。故 $\|u\|\le N_q(g)\le N_q(h)\le\|u\|$。

若允许 $p=\infty$，(b)、(c) 的通常结论不普遍成立。取离散 $\mathbf N$、质量 $\mu(\{n\})=2^{-n}$、$F=\mathbf R$，$u$ 为自由超滤极限。它在单点示性函数上为零而在 $1$ 上取 $1$；(b) 的有限可加变差在总集上为 $1$ 却没有任何原子质量，(c) 的 $L^1$ 密度也不可能存在。

**d)** 可分自反 $F$ 的对偶亦可分。由 §1 命题 12，所得 $F'$ 值弱星可测密度强可测。对 $1<p<\infty$，(c) 识别 $(L_F^p)'=L_{F'}^q$。对 $F'$ 再用同一结论，得到典范双对偶 $L_{F''}^p=L_F^p$，故自反。

---

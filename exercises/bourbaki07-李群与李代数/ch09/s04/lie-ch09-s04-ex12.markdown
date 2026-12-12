## 题面

**第 12 题** ¶

假定 G 是单连通的；对所有 $\alpha \in \mathrm{R}(\mathrm{G},\mathrm{T})$，置 $t_{\alpha} = \exp (\frac{1}{2} K_{\alpha})$。置 $\mathrm{N} = \mathrm{N}_{\mathrm{G}}(\mathrm{T})$，并用 $\varphi : \mathrm{N} \to \mathrm{W}$ 表示典则映射。设 B 是 $\mathrm{R}(\mathrm{G},\mathrm{T})$ 的一个基；选取元素 $n_{\alpha}$（在 $(\mathrm{N} \cap \mathrm{S}_{\alpha}) - (\mathrm{T} \cap \mathrm{S}_{\alpha})$ 中，对所有 $\alpha \in \mathrm{B}$）。

**a)** 证明 $\varphi(n_{\alpha}) = s_{\alpha}$ 且 $n_{\alpha}^{2} = t_{\alpha}$，从而 $n_{\alpha}^{4} = 1$。

**b)** 设 $\alpha$ 与 $\beta$ 是 B 的两个不同元素，并设 $m_{\alpha \beta}$ 是 $s_{\alpha}s_{\beta}$ 在 W 中的阶。证明

$$
\begin{array}{r l} {n _ {\alpha} n _ {\beta} = n _ {\beta} n _ {\alpha}} & {\mathrm{if} m _ {\alpha \beta} = 2} \\ {n _ {\alpha} n _ {\beta} n _ {\alpha} = n _ {\beta} n _ {\alpha} n _ {\beta}} & {\mathrm{if} m _ {\alpha \beta} = 3} \\ {(n _ {\alpha} n _ {\beta}) ^ {2} = (n _ {\beta} n _ {\alpha}) ^ {2}} & {\mathrm{if} m _ {\alpha \beta} = 4} \\ {(n _ {\alpha} n _ {\beta}) ^ {3} = (n _ {\beta} n _ {\alpha}) ^ {3}} & {\mathrm{if} m _ {\alpha \beta} = 6} \end{array}
$$

（例如若 $m_{\alpha\beta}=3$，则 $(s_{\alpha}s_{\beta})s_{\alpha}(s_{\alpha}s_{\beta})^{-1}=s_{\beta}$ 且 $s_{\alpha}s_{\beta}(\alpha)=\beta$；证明 $n_{\alpha}n_{\beta}n_{\alpha}n_{\beta}^{-1}n_{\alpha}^{-1}n_{\beta}^{-1}$ 属于 $S_{\beta}$，并由 $S_{\alpha}\cap S_{\beta}\cap T=\{e\}$ 得出结论）。

**c)** 由 b) 推出，存在唯一的截面 $\nu: W \to N$（$\varphi$ 的），使得 $\nu(s_{\alpha}) = n_{\alpha}$，且 $\nu(ww') = \nu(w)\nu(w')$（当 $l(ww') = l(w) + l(w')$ 时）（其中 $l(w)$ 表示 w 关于生成系 $(s_{\alpha})_{\alpha \in \mathbb{B}}$ 的长度；参见~第 VI 章，§1，节 5，命题 5）。置 $n_w = \nu(w)$。

**d)** 设 $W^{*}$ 是 N 中由诸 $n_{\alpha}$ 生成的子群；证明 $W^{*} \cap T$ 是子群 $T_{2}$（T 中由阶 $\leq 2$ 的元素组成），且 W 可与 $W^{*}/T_{2}$ 等同。

**e)** 设 $w \in \mathrm{W}$ 满足 $w^2 = 1$；证明 $n_w^2 = \prod_{\alpha \in \mathrm{R}_w} t_\alpha$，其中 $\mathrm{R}_w$ 是正根 $\alpha$（满足 $w(\alpha) < 0$）组成的集合（写 $w = s_{\alpha_1} \ldots s_{\alpha_r}$，其中 $r = l(w)$ 且 $\alpha_i \in \mathrm{B}$；应用 c) 以及第 VI 章，§1，节 6，命题 17 的推论 2）。

$f$ ) 假定 $\mathrm{G}$ 是概单的。设 $c$ 是 $\mathrm{W}$ 中的一个 Coxeter 变换，$h$ 是 $\mathrm{W}$ 的 Coxeter 数（第 VI 章，§1，节 11）。证明 $n_c^h = \prod_{\alpha \in \mathbb{R}_+}t_\alpha$（利用 $c$）、$e$）以及第 V 章，§6 的习题 2）。

## 解答

**a)** 单连通假设使 $\ker(\exp|_{\mathfrak t})$ 以简单根的结点向量为基。每个 $K_\alpha$ 都是这些基向量之一的 Weyl 共轭，故是此格中的本原向量。根对应的同态 $\mathrm{SU}(2)\to G$ 把标准极大环面的格生成元送到 $K_\alpha$，因本原性，其限制单射，故此同态的中心核平凡。于是 $S_\alpha\simeq\mathrm{SU}(2)$。在 $\mathrm{SU}(2)$ 中，标准环面正规化子中不在环面内的元素形如
$$
\begin{pmatrix}0&u\\-\bar u&0\end{pmatrix}\qquad (|u|=1).
$$
它们均平方为 $-I$，且其共轭作用在 $\mathfrak t$ 上是 $s_\alpha$（反转根环面，逐点固定 $\ker d\alpha$）。故 $n_\alpha^2=t_\alpha$ 且 $n_\alpha^4=1$。

**b)** 两个不同简单根的根环面相交为单位元，因为 $K_\alpha,K_\beta$ 是同一单连通环面的格基的一部分。因此
$$
S_\alpha\cap S_\beta\cap T=\{1\}.
$$
设 $m=3$，记 $A=n_\alpha n_\beta n_\alpha$、$B=n_\beta n_\alpha n_\beta$。由反射编辫关系，$AB^{-1}\in T$。又
$$
AB^{-1}=(n_\alpha n_\beta)n_\alpha(n_\alpha n_\beta)^{-1}n_\beta^{-1}\in S_\beta,
$$
因为 $s_\alpha s_\beta(\alpha)=\beta$，而正规化元按对应 Weyl 元共轭各根子群。交换 $\alpha,\beta$，得 $BA^{-1}\in S_\alpha$，遂 $A=B$。

设 $m=2k$，取 $A=(n_\alpha n_\beta)^k$、$B=(n_\beta n_\alpha)^k$。二者的 Weyl 像均为该偶阶二面体的最长元，在 $\alpha,\beta$ 所张的平面上为 $-1$，故 $A$ 正规化 $S_\alpha,S_\beta$。利用
$$
B=n_\alpha^{-1}An_\alpha=n_\beta A n_\beta^{-1}
$$
得 $AB^{-1}\in S_\alpha\cap S_\beta\cap T$，故 $A=B$。这同时给出 $m=2,4,6$ 的关系。

**c)** 令 $n_w$ 为 $w$ 的任一约化字中反射对应的诸 $n_\alpha$ 的积。Coxeter 群的约化字定理和 b) 保证定义无歧义；长度可加时拼接约化字给出乘法式。反过来，对约化字逐个使用乘法式即得到唯一性。

**d)** 简单结点向量成格基，所以 $t_\alpha=n_\alpha^2$ 生成 $T_2$。正规化作用保持 $T_2$，而 $W^*/T_2$ 中各 $n_\alpha T_2$ 满足二次关系和编辫关系。Coxeter 表示给出 $W\to W^*/T_2$，在生成元上它与 $W^*/T_2\to W$ 互逆，故 $W^*\cap T=T_2$。

**e)** 对题设约化字设 $\gamma_j=s_{\alpha_1}\cdots s_{\alpha_{j-1}}(\alpha_j)$。由 c) 可用反序约化字写 $n_{w^{-1}}$。从 $n_wn_{w^{-1}}$ 的中央相邻对开始逐一提出平方，利用
$n t_\alpha n^{-1}=t_{w'(\alpha)}$（$w'$ 为 $n$ 的 Weyl 像），得到
$$
n_wn_{w^{-1}}=\prod_{j=1}^r t_{\gamma_j}.
$$
这些 $\gamma_j$ 正好是 $w^{-1}$ 送到负根的各个正根。因 $w=w^{-1}$，即为所求。

**f)** 先取二部 Dynkin 图所得的 Coxeter 元 $c=c'c''$，记 $a=n_{c'}$、$b=n_{c''}$。第 V 章 §6 习题 2 给出最长元的交错约化字。若 $h=2k$，则 $n_{w_0}=(ab)^k$。若 $h=2k+1$，则
$n_{w_0}=(ab)^ka=b(ab)^k$，将这两个式子相乘得到 $n_{w_0}^2=(ab)^h$。两种情形下 e) 都给出
$$
(ab)^h=n_{w_0}^2=\prod_{\alpha>0}t_\alpha.
$$
任一提升 $x$ 的 $h$ 次幂都相同：若另一个提升是 $tx$，比值为 $\prod_{j=0}^{h-1}c^j(t)$，这是 $T$ 上一个连续同态，微分为 $\sum_j c^j=0$，因为 $c$ 的阶为 $h$ 且无非零不动向量，故比值为 $1$。任一 Coxeter 元都在 $W$ 中共轭于上述 $c$；任一 Weyl 元也都固定乘积 $\prod_{\alpha>0}t_\alpha$，因为它置换无序根对 $\{\alpha,-\alpha\}$ 且 $t_{-\alpha}=t_\alpha$。故等式对任意 $c$ 成立。

---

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

---

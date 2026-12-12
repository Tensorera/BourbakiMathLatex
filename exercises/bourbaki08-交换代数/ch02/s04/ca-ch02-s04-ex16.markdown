## 题面

**第 16 题** ¶

(a) 设 A 是一个绝对平坦的（交换）环（第 I 章 §2 习题 17）。证明 X = Spec(A) 是一个全不连通的紧空间，A 的每个素理想 p 都是极大的，并且 $A_{p}$ 典范地同构于域 A/p（首先证明：对所有 f ∈ A，V(f) 在 X 中既开又闭；另一方面利用 §3 习题 9）。

**(b)** 证明映射 $\mathfrak{a}\mapsto\mathrm{V}(\mathfrak{a})$ 是 A 的理想组成的集合到 X 的闭子集组成的集合上的一个双射。此外，下列条件等价：( $\alpha$ ) V(a) 是开的；( $\beta$ ) a 是有限生成的；( $\gamma$ ) a 由一个幂等元生成；( $\delta$ ) A/a 是一个投射 A-模。

\* (c) 设 $\tilde{A}$ 是 $X$ 上的结构环层。证明每个 $\tilde{A}$ -模 $\mathcal{F}$ 都形如 $\tilde{E}$ ，其中 $E$ 是一个在相差一个唯一同构的意义下确定的 A-模（取 $E = \Gamma(X, \mathcal{F})$ ，并利用 $X$ 的每一点都有一个由既开又闭的邻域组成的基本系这一事实）。设 $a$ 是 $A$ 的任意一个理想，证明 $\operatorname{Hom}_A(a, E)$ 等同于 $\Gamma(X - V(a), \tilde{E})$ （注意 $X - V(a)$ 是诸 $X_e$ 之并，其中 $e$ 取遍幂等元 $e \in a$ 组成的集合）。由此推出：为使 $E$ 是一个内射 A-模，必须且只需 $\tilde{E}$ 是松弛的。*

**(d)** 设 A 是一个环，$\mathfrak{N}$ 是它的幂零根。下列性质等价：

(α) $A/\mathfrak{N}$ 是绝对平坦的。

(β) $\mathbf{X} = \operatorname{Spec}(\mathbf{A})$ 是 Hausdorff 的。

(γ) X 的每一点都是闭的（换言之，A 的每个素理想都是极大的）。

（利用 § 3 的习题 9。）

## 解答

**(a)** 绝对平坦给 $f=f^2g$。令 $e=fg$，则 $e^2=e$ 且 $(f)=(e)$，故所有 $D(f)=D(e)$ 都开闭。整环若绝对平坦，由 $a=a^2b$ 对 $a\ne0$ 消去 $a$ 可知每个非零元是单位。故每个素商 $A/\mathfrak p$ 都是域，$\mathfrak p$ 极大。由 §3 练习 9，$A_\mathfrak p$ 是域，且剩余域自然为 $A/\mathfrak p$，所以两者同构。谱由开闭基本集分离任意两个不同点，故 Hausdorff 且全不连通；加上素谱拟紧性就是所需紧性。

**(b)** 绝对平坦性传给任意商，且绝对平坦环约化：$x=x^2y$ 迭代后若 $x$ 幂零即为零。故每个理想都是根理想，$V$ 因此为所述双射。若 $V(\mathfrak a)$ 开，则其补紧，可由有限多个 $D(f)$（$f\in\mathfrak a$）覆盖，故用对应有限个 $f$ 生成的理想具有相同的 $V$，因而就是 $\mathfrak a$。反之，有限个生成元可各换为生成同一主理想的幂等元 $e_i$，总的理想由 $1-\prod_i(1-e_i)$ 生成，后者幂等。若 $\mathfrak a=(e)$ 幂等，则 $V(\mathfrak a)$ 开闭且 $A/\mathfrak a\simeq A(1-e)$ 投射。最后若商投射，$\mathfrak a$ 是正则模的直因子，投射到该直因子的 $A$-线性映射由在 $1$ 处的值 $e$ 决定，其幂等性给 $\mathfrak a=Ae$ 且 $e^2=e$。

**(c)** 令 $E=\Gamma(X,\mathcal F)$，由结构层作用有自然态射 $\widetilde E\to\mathcal F$。对任意 $x$，一个茎元素可在某开邻域表示，缩至开闭邻域 $U$，从补集以零延拓为全局截面。这使茎映射满射。若全局截面 $s$ 在 $x$ 的芽为零，取 $x$ 的开闭邻域 $D(e)$ 使 $s$ 在其上为零，则 $es=0$ 而 $e\notin\mathfrak p_x$，故 $s$ 在 $E_{\mathfrak p_x}$ 中为零。因分母的像在茎中可逆，这也给出任意局部化元素的单射性。故层态射为同构。全局截面恢复原模 $\Gamma(X,\widetilde E)=E$（仿射结构层的标准性质），并对态射自然，于是给出所述唯一性。

任一理想 $\mathfrak a$ 是其中幂等元所生成主理想 $Ae$ 的有向并：两个这样的主理想之和由 $e+f-ef$ 生成。故 $\operatorname{Hom}_A(\mathfrak a,E)$ 是各 $\operatorname{Hom}_A(Ae,E)\simeq eE$ 的相容族。$eE$ 也就是 $\Gamma(D(e),\widetilde E)$，通过在补集上补零来识别；而 $X\setminus V(\mathfrak a)=\bigcup_{e\in\mathfrak a,\ e^2=e}D(e)$。层粘合给出题求同构，并使从 $A$ 限制到 $\mathfrak a$ 对应于从 $X$ 限制到此开集。由 Baer 判准，内射性恰要求所有这些限制满射；这等价于松弛，因为任何从大开集到小开集的延拓亦可先延到全空间。

**(d)** 取幂零根之商不改变谱。由 (a)，$(\alpha)\Rightarrow(\beta)$，而 Hausdorff 显然蕴含 $(\gamma)$。若每个素理想极大，$A/\mathfrak N$ 在各极大理想处的局部化是约化且只有一个素理想的局部环，所以该唯一素理想就是零，局部化为域。由 §3 练习 9，$A/\mathfrak N$ 绝对平坦。

---

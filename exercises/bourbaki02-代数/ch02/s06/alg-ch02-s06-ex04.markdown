## 题面

设 $(\mathbf{F}_{\alpha}, f_{\beta \alpha})$ 是 A-模的一个正向系统。

(a) 对每个 A-模 E，定义一个典范 Z-模同态

$$
\varepsilon : \varinjlim \operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \mathrm{F} _ {\alpha}) \rightarrow \operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \varinjlim \mathrm{F} _ {\alpha}).
$$

(b) 证明：若 E 是有限生成的，则 $\varepsilon$ 是单射。给出一个例子，其中 $\varepsilon$ 不是单射（参见习题 3，取 $E = \lim F_{\alpha}$ ）。

(c) 证明若 E 是有限生成的且诸 $f_{\beta\alpha}$ 都是单射，则 $\varepsilon$ 是满射。给出一个例子，其中 $E = \lim_{\longrightarrow} F_{\alpha}$ 是自由的，诸 $f_{\beta\alpha}$ 是单射，并且 $\varepsilon$ 不是满射。

(d) 证明：如果 $\mathbf{E}$ 是投射的且有限生成的， $\varepsilon$ 是双射。

$^{*}(e)$ 设 A 是一个整环，a 是 A 的一个非有限生成的理想。若 $(a_{\alpha})$ 是包含在 a 中的有限生成理想的族，证明 E = A/a 典范同构于诸 $F_{\alpha} = A/a_{\alpha}$ 的正向极限，但同态 $\varepsilon$ 不是满射。\*

## 解答

记 $F=\varinjlim F_\alpha$，$i_\alpha:F_\alpha\to F$ 为典范映射。

**(a)** 各映射 $\operatorname{Hom}_A(E,F_\alpha)\to\operatorname{Hom}_A(E,F)$，$g\mapsto i_\alpha g$，与过渡映射（后合成 $f_{\beta\alpha}$）相容，并保持加法。由极限的泛性质，它们诱导所求的 $\mathbf Z$-线性 $\varepsilon$。

**(b)** 设 $E$ 由 $x_1,\ldots,x_r$ 生成，某一级的 $g:E\to F_\alpha$ 的类被 $\varepsilon$ 送为零。每个 $i_\alpha(g(x_j))=0$，故由习题 2，在某个后续级 $g(x_j)$ 消失。取一个共同更后的 $\beta$，就有 $f_{\beta\alpha}g(x_j)=0$ 对所有 $j$ 成立，所以 $f_{\beta\alpha}g=0$，而 $g$ 的类为零。这证明单射。

反例取习题 3 中的系统，令 $E=\mathbf U_p$。第 $0$ 级的恒等映射 $g:E\to F_0$ 在第 $m$ 级的像是乘 $p^m$，它满射到非零群 $\mathbf U_p$，所以始终非零。故它在 $\varinjlim\operatorname{Hom}_{\mathbf Z}(E,F_n)$ 中的类非零，而 $F=0$，故在靶中的像为零。题面提示若写成 $E=\varinjlim F_n$，则 $E=0$，不能给出反例；这里用该系统的一个级作为 $E$。

**(c)** 若过渡映射均单射，习题 2 的判据说明 $i_\alpha$ 均单射，可把各 $F_\alpha$ 看作 $F$ 中的子模。给定 $h:E\to F$，有限个生成元的像都属于某个共同的 $F_\beta$，所以整个 $h(E)$ 落在这个子模中，$h$ 就通过 $F_\beta$ 分解。故 $\varepsilon$ 满射。

反例取非零环 $A$，令 $F_n=\bigoplus_{j=1}^n A$，以自然包含为过渡映射。极限 $E=\bigoplus_{j\ge1}A$ 自由，但 $\operatorname{id}_E$ 不通过任何 $F_n$ 分解，因为它的像含第 $n+1$ 个基元。故 $\varepsilon$ 不满射。

**(d)** 由 (b) 已知单射。若 $h:E\to F$，取一个有限秩自由模 $P$ 满射到 $E$，由投射性选截面 $s:E\to P$。记投影 $r:P\to E$，故 $rs=\operatorname{id}_E$。有限多个基元在 $hr$ 下的像可在某个 $F_\beta$ 中选提升；由于 $P$ 自由，这些提升给出 $g:P\to F_\beta$，满足 $i_\beta g=hr$。于是 $gs$ 给出 $h$ 的提升。这证明满射。

**(e)** 有限生成子理想按包含有向，它们的并为 $\mathfrak a$（每个元素属于其生成的主理想）。从各 $A/\mathfrak a_\alpha$ 到 $A/\mathfrak a$ 的商映射诱导极限映射。它满射；若某一级的 $a+\mathfrak a_\alpha$ 在 $A/\mathfrak a$ 中为零，则 $a\in\mathfrak a$，把 $a$ 纳入一个包含 $\mathfrak a_\alpha$ 的有限生成子理想即可使该元素在后级变为零。因此典范极限映射同构。

若恒等映射 $A/\mathfrak a\to A/\mathfrak a$ 在 $\varepsilon$ 的像中，则有某个 $A$-线性 $g:A/\mathfrak a\to A/\mathfrak a_\alpha$，其复合商映射是恒等。将 $g(1+\mathfrak a)$ 写为 $b+\mathfrak a_\alpha$，就有 $1-b\in\mathfrak a$ 且 $\mathfrak a b\subseteq\mathfrak a_\alpha$（由 $A$-线性）。任意 $a\in\mathfrak a$ 满足 $a=ab+a(1-b)$，故 $\mathfrak a=\mathfrak a_\alpha+A(1-b)$，有限生成，矛盾。因此 $\varepsilon$ 不满射。

---

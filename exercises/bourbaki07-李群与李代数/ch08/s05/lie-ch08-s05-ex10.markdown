## 题面

**第 10 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 h 为 g 的分裂嘉当子代数，且 $(X_{\alpha})_{\alpha\in\mathbb{R}}$ 为 $(\mathfrak{g},\mathfrak{h})$ 中的谢瓦莱系，参见~§2第4节。若 $\alpha\in R$，置

$$
\theta_ {\alpha} = e ^ {\mathrm{ad} X _ {\alpha}} e ^ {\mathrm{ad} X _ {- \alpha}} e ^ {\mathrm{ad} X _ {\alpha}},
$$

并以 $\overline{W}$ 表示 $\operatorname{Aut}_{e}(\mathfrak{g},\mathfrak{h})$ 中由 $\theta_{\alpha}$ 生成的子群。

**a)** 证明 $\varepsilon (\overline{\mathrm{W}}) = \mathrm{W}(\mathrm{R})$。

**b)** 令 $s \in \overline{\mathrm{W}}$，令 $w = \varepsilon(s)$。证明

$$
s (X _ {\alpha}) = \pm X _ {w (\alpha)} \quad \text {   for   all   } \alpha \in \mathrm{R}.
$$

（使用§2的习题5。）

**c)** 令 M 为 $\varepsilon : \overline{\mathrm{W}} \to \mathrm{W}(\mathrm{R})$ 的核。证明 M 包含于 $f(\mathrm{T}_{\mathrm{Q}})$ 的子群，该子群由元素 $f(\varphi)$ 组成，其中 $\varphi^2 = 1$。证明 M 包含由下式定义的元素 $f(\varphi_{\alpha})$，其中 $\varphi_{\alpha}(\beta) = (-1)^{\langle \beta, \alpha^{\vee} \rangle}$（注意 $\theta_{\alpha}^{2} = f(\varphi_{\alpha})$。）

$d)$ *令 $\varphi\in\mathrm{Hom}(\mathbf{Q},\{\pm1\})$。证明 $f(\varphi)$ 属于 M，当且仅当 $\varphi$ 延拓为一个从 P 到 $\{\pm1\}$ 的同态。（充分性由 M 包含 $f(\varphi_{\alpha})$ 这一事实得到。为证明必要性，化归到 $k=\mathbf{Q}$ 的情形，并使用 M 包含于 $f(\mathrm{T}_{\mathrm{Q}})\cap\mathrm{Aut}_{e}(\mathfrak{g})=\mathrm{Im}(\mathrm{T}_{\mathrm{P}})$ 的事实，参见~§7，习题26 $d)$。推出 M 同构于群 $\mathrm{Q}/(\mathrm{Q}\cap2\mathrm{P}).^{13}$ 的对偶。

## 解答

**a)** 取标准秩一三元组，其中 $E=X_\alpha,\ F=-X_{-\alpha}$。题中三个指数算子来自矩阵 $\exp(E)\exp(-F)\exp(E)$，它在标准二阶表示中为 $\left(\begin{smallmatrix}0&1\\-1&0\end{smallmatrix}\right)$。因而 $\theta_\alpha$ 在 $\mathfrak h$ 上是 $s_\alpha$，各 $s_\alpha$ 生成 $W$。

**b)** 整 Chevalley 格由简单逆根和全部根向量生成。根串除幂公式表明括号指数 $\exp(\pm\operatorname{ad}X_\alpha)$ 在该格上取整数系数，且互为逆。故 $\overline W$ 保持此格，并把根 $\beta$ 的秩一格同构地送到根 $w\beta$ 的秩一格，其系数只能为 $\pm1$。

**c)** 若 $w=1$，根空间上的符号由简单根上的符号确定，并经括号乘法延拓成 $Q$ 的特征。秩一矩阵的平方为 $-I$，在权为 $m$ 的 $\mathfrak{sl}_2$ 权空间上作用为 $(-1)^m$。因此 $\theta_\alpha^2=f(\varphi_\alpha)$。

**d)** 简单逆根是 $\operatorname{Hom}(P,\mathbf Z)$ 的基，故它们模二给出 $\operatorname{Hom}(P,\{\pm1\})$ 的生成元。由 c) 得到充分性。反过来，写 $f(\varphi)$ 为一个 $\theta_\alpha^{\pm1}$ 的字。该字在整 Chevalley 格上的矩阵不随特征零基域而变，而且其 Weyl 像平凡，故可在 $\mathbf Q$ 上检验。用 §7 习题 26(d) 的 $f(T_Q)\cap\operatorname{Aut}_e=\operatorname{Im}(T_P)$，取延拓 $P\to\mathbf Q^\times$，再复合有理数的符号得到所求。一个 $Q$ 的符号特征能延拓，当且仅当它杀掉 $Q\cap2P$。必要性显然，充分性由把 $Q/(Q\cap2P)$ 的线性泛函延拓到 $P/2P$ 得出。

---

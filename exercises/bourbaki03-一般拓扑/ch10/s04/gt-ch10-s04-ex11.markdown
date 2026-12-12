## 题面

¶ a) 设 X 是完全正则空间，Y 是 X 的闭子空间；映射 $\varphi: u \to u|\mathbf{Y}$ （由 $\mathcal{C}^{\infty}(\mathbf{X}; \mathbf{R})$ 到 $\mathcal{C}^{\infty}(\mathbf{Y}; \mathbf{R})$ 中）是范数 $\leqslant 1$ 的连续线性映射。若 X 正规，则 $\varphi$ 是满射的严格态射；又若用 $\mathbf{X}_{\mathbf{Y}}$ 表示把 Y 的一切点等同起来所得的 X 的商空间（ $\mathbf{X}_{\mathbf{Y}}$ 由第 IX 章，§ 4 的习题 15 是正规的），则 $\varphi$ 的核（作为赋范空间）可等同于 $\mathcal{C}^{\infty}(\mathbf{X}_{\mathbf{Y}}; \mathbf{R})$ 中由在 $\omega$ （Y 在 $\mathbf{X}_{\mathbf{Y}}$ 中的典范像）处取值为零的函数所组成的子空间。

b) 假设 X 可度量化，且 Y 在 X 中的边界是可数型的。证明 $\varphi: u \to u|Y$ 是一个具有右逆的严格态射（第 III 章，§ 6，第 2 号，命题 3）。[设 $d$ 是与 X 的拓扑相容的度量；设 $(a_n)$ 是 Fr (Y) 中的点列，在 Fr (Y) 中稠密，并设 $\mathbf{V}_{n,m}$ 是点 $x \in \mathbf{X}$ 中使 $d(x, a_n) < \mathrm{i}/m$ 且 $d(x, \mathbf{Y}) > \mathrm{i}/2m$ 者所成之集；构造连续映射族 $f_{n,m}: \mathbf{X} \to [\mathrm{o}, \mathrm{i}]$ ，使 $f_{n,m}$ 的支集含于 $\mathbf{V}_{n,m}$ ，且使 $\sum_{n,m} f_{n,m}(x) = \mathrm{i}$ 对一切 $x \in \complement Y$ 成立，而族 $(f_{n,m})$ 在 $\complement Y$ 的每点的某个邻域中一致可和。然后证明：对每个 $v \in \mathcal{C}^\infty(\mathbf{Y}; \mathbf{R})$ ，函数 $u$ （它与 $v$ 在 Y 上相合，且等于 $\sum_{n,m} v(a_n) f_{n,m}(x)$ （对一切 $x \in \complement Y$ ））属于 $\mathcal{C}^\infty(\mathbf{X}; \mathbf{R})$ ，且使得 $\varphi(u) = v.$ ] (*)

## 解答

**(a)** 限制映射不增加一致范数，故为范数至多 \(1\) 的连续线性映射。若 \(X\) 正规，Tietze 延拓对每个有界连续实函数提供保范数的延拓，故限制满。商范数给出值域原范数：任一延拓范数不小于原函数范数，而保范数的延拓达到它。因此限制为严格态射。核中函数在 \(Y\) 为零，可唯一经塌缩商 \(X_Y\) 分解为在 \(\omega\) 为零的连续函数。商映射满，故这种对应保持一致范数；反向通过拉回得到。

**(b)** 可直接构造保范数的线性右逆，而且不需要边界可数型。设 \(X,Y\) 非空。对 \(x\in X\setminus Y\)，置 \(\delta_x=d(x,Y)>0\)，取 \(a_x\in Y\) 满足 \(d(x,a_x)<2\delta_x\)，并取球 \(U_x=B(x,\delta_x/3)\subset X\setminus Y\)。度量空间仿紧，取从属于 \((U_x)\) 的局部有限连续单位分解 \((p_i)\)，并把每个 \(p_i\) 配给其从属的 \(U_{x_i}\) 与 \(a_{x_i}\)。对 \(v\in C_b(Y;\mathbf R)\)，令
\[
 E(v)(z)=
 \begin{cases}
 v(z),&z\in Y,\\
 \displaystyle\sum_i p_i(z)v(a_{x_i}),&z\notin Y.
 \end{cases}
\]
它在 \(X\setminus Y\) 连续，且由非负权之和为 \(1\) 有 \(\|E(v)\|\le\|v\|\)。若 \(p_i(z)>0\)，则 \(d(z,x_i)<\delta_{x_i}/3\)，从而 \(\delta_{x_i}\le(3/2)d(z,Y)\)，并有
\[
 d(z,a_{x_i})<(7/3)\delta_{x_i}\le(7/2)d(z,Y).
\]
当 \(z\to y\in Y\) 时，所有有贡献的 \(a_{x_i}\) 一致趋近 \(y\)。由 \(v\) 在 \(y\) 连续，其加权平均趋于 \(v(y)\)。故 \(E(v)\) 在全 \(X\) 连续。定义显然线性且限制 \(E(v)|_Y=v\)，所以 \(E\) 是连续右逆，限制严格。若 \(Y=\varnothing\) 或 \(Y=X\)，分别直接用零映射或恒等。

---

## 题面

设 $k$ 是一个域，$L$ 是 $k$ 的一个扩张。证明下列条件是等价的：

(i) L 是一个有限生成的纯超越扩张的可分代数扩张。

(ii) $L$ 是 $k$ 的一个可分扩张，且

$$
[ \Omega_ {L / k}: L ] = \operatorname{tr} \cdot \deg_ {k} L <   + \infty .
$$

（为证明 (ii) $\Rightarrow$ (i)，我们可以如下进行：设 L 中的 $x_{1},\ldots ,x_{n}$ 使得 $dx_{1},\ldots ,dx_{n}$ 构成 $\Omega_k(\mathbf{L})$ 的一组基，并令 $\mathbf{K} = k(x_1,\dots,x_n)$ 。首先证明 $\operatorname {tr.deg}_k(\mathbf{K}) = n$ ，从而 K 是 $k$ 的一个纯超越扩张。设 $\mathbf{L}'$ 是包含在 L 中的 K 的一个有限代数扩张。通过将典范映射 $u:\Omega_k(\mathbf{K})\otimes_\mathbf{K}\mathbf{L}'\to \Omega_k(\mathbf{L}')$ 与典范映射 $\Omega_k(\mathbf{K})\otimes_\mathbf{K}\mathbf{L}\to \Omega_k(\mathbf{L})$ 相比较，证明 $u$ 是单射。计算 $[\Omega_k(\mathbf{L}'):\mathbf{L}']$ （V，第 134 页，推论 1）。由此推出 $u$ 是双射，从而 $\Omega_{\mathbf{K}}(\mathbf{L}') = 0$ 。证明 $\mathbf{L}'$ 在 K 上可分；由此推出 L 在 K 上可分。）

## 解答

设 (i) 成立，取有限可分超越基 $x_1,\ldots,x_n$，令 $K=k(x_1,\ldots,x_n)$。$L/k$ 可分，通过可分代数扩张的微分比较同构
$$
\Omega_{K/k}\otimes_K L\xrightarrow{\sim}\Omega_{L/k}
$$
可知 $dx_1,\ldots,dx_n$ 是一组基，故有 (ii)。

反之，特征零时取任一有限超越基即得结论。设特征为 $p>0$。对正特征域扩张，$p$-基的微分给出 Kähler 微分空间的一组基；反之，微分线性无关当且仅当对应元素在底域与 $p$ 次幂生成的域上 $p$-无关。这可由指数一扩张的单项式基验证：底域及所有 $p$ 次幂的微分为零，而赋予各 $p$-基元素任意导数值都唯一延拓为导子。因此，选取微分构成 $\Omega_{L/k}$ 的一组基的 $x_1,\ldots,x_n$ 后，这些元素是 $L/k(L^p)$ 的 $p$-基。由习题 2，因 $L/k$ 可分且 $n=\operatorname{trdeg}_k L$，它们是可分超越基，得到 (i)。

也可按提示验证代数可分性：令 $K=k(x_1,\ldots,x_n)$，取 $L/K$ 的任一有限子扩张 $L'/K$。$\Omega_{K/k}\otimes_K L'\to\Omega_{L'/k}$ 把基 $dx_i$ 送到在更大的 $\Omega_{L/k}$ 中仍线性无关的族，故为单射。有限生成可分扩张 $L'/k$ 的微分维数为 $\operatorname{trdeg}_k L'=n$，因此该映射是同构；微分正合列给出 $\Omega_{L'/K}=0$。对有限代数扩张，这等价于可分，故所有 $L'$ 可分，并得到 $L/K$ 可分。

---

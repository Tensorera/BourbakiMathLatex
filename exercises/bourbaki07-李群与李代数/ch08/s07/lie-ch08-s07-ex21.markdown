## 题面

**第 21 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\lambda, \mu \in \mathrm{P}_{++}$。令 E、F、G 为单 $\mathfrak{g}$-模，其最高权为 $\lambda, \mu, \lambda + \mu$，令 $n$ 为满足 $\geq 1$ 的整数。若 $\omega$ 是 E 的一个重数为 $n$ 的权，则 $\omega + \mu$ 是 G 的一个重数 $\geq n$ 的权。（有 $\mathrm{G}^{\omega + \mu} \subset \bigoplus_{\nu + \sigma = \omega + \mu} \mathrm{E}^{\nu} \otimes \mathrm{F}^{\sigma}$。若 $\dim \mathrm{G}^{\omega + \mu} < n$，则 $\mathrm{G}^{\omega + \mu}$ 到 $\mathrm{E}^{\omega} \otimes \mathrm{F}^{\mu}$ 的投影形如 $\mathrm{E}' \otimes \mathrm{F}^{\mu}$，其中 $\mathrm{E}'$ 真包含于 $\mathrm{E}^{\omega}$。通过选取 E 和 F 的适配基并仿照命题10的证明，由此导出矛盾。）

## 解答

令 $p:G_{\omega+\mu}\to E_\omega\otimes F_\mu$ 为自然投影。若像为真子空间，取非零 $\ell$ 在 $E_\omega$ 上消掉该像，并取 $m$ 在 $F_\mu$ 上非零；延为只在该权上非零的线性形式。负根指数从最高权向量的轨道张成各自的模（可用 PBW 抽取指数多项式的各系数）。选取能使 $\ell(uv_\lambda)$ 和 $m(uv_\mu)$ 分别非零的两个有限参数字，将它们相接后两者都成为非零多项式。由于 $k$ 无限，可以同时取非零。于是 $\ell\otimes m$ 在 $G$ 的这个轨道向量上取非零值，而它只检验权 $\omega+\mu$ 的上述投影，矛盾。故 $p$ 满射，得到所求重数下界。

---

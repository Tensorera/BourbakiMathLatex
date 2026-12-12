## 题面

设 X 为局部紧空间。设 $\Lambda: t \mapsto \lambda_{t}$ 为一个 $\mu$ -适宜映射，把 T 映入 $\mathcal{M}_{+}(X)$ 中。设 g 为 X 上的一个函数，为正、普遍可测且局部有界。证明族 $t \mapsto g \cdot \lambda_{t}$ 是 $\mu$ -适宜的，且

$$
\int (g \cdot \lambda_ {t}) d \mu (t) = g \cdot \int \lambda_ {t} d \mu (t)
$$

在下列每个条件下成立：a) $g$ 对测度 $\int \lambda_t d\mu(t)$ 是适度的；b) 诸测度 $\lambda_t$ 有界。

## 解答

令 \(\nu_\eta=\int\lambda_t\,d\eta(t)\) 对任意 \(0\le\eta\le\mu\)，故 \(\nu_\eta\le\nu=\nu_\mu\)。记 \(\gamma_t=g\cdot\lambda_t\)，它由 \(g\) 普遍可测且局部有界定义。若 \(f\ge0\) 下半连续，则 \(gf\) 普遍可测，并且由密度积分公式
\[
 \gamma_t^\bullet(f)=\lambda_t^\bullet(gf),\qquad
 (g\cdot\nu_\eta)^\bullet(f)=\nu_\eta^\bullet(gf).
\]
在 (a) 的条件下，\(gf\) 零于 \(\nu\)-适度集之外，故也 \(\nu_\eta\)-适度，可用 §3 命题 5(a)。在 (b) 的条件下每个 \(\lambda_t\) 有限，可用命题 5(c)。两种情况下都给出 \(t\mapsto\lambda_t^\bullet(gf)\) 对 \(\eta\) 可测，且其本质积分为 \(\nu_\eta^\bullet(gf)\)。

先在 \(f\in\mathcal K_+(X)\) 上应用这个结论，右侧有限，因为 \(g\) 在支撑上有界，故 \(\gamma_\bullet\) 标量本质可积，且其 \(\eta\)-积分测度正是 \(g\cdot\nu_\eta\)。对一般下半连续 \(f\ge0\) 的等式于是正是 \(\eta\)-预适宜。对所有 \(\eta\le\mu\) 成立，故所得核 \(\mu\)-适宜，且取 \(\eta=\mu\) 给出题述等式。

---

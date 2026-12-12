## 题面

**第 5 题**

设 $\mathbf{K}$ 是特征为 $p > 0$（$p$ 为素数）。令 $\mathfrak{g}$ 为 $\mathbf{K}$，具有一组基，并规范地识别为其包络代数 U 的子模。对于 $\phi$ 的 K-模 $\mathfrak{g}$ 成为 $p$-映射的充要条件是 $x \mapsto x^p - \phi(x)$ 是关于 $\lambda \mapsto \lambda^p)$ 的半线性映射，它将 $\mathfrak{g}$ 映入 U 的中心。推出，若 $(b_{\lambda})$ 是 $\mathfrak{g}$，则存在 $p$ -映射定义在 $\mathfrak{g}$ 上的充要条件是，对所有 $\lambda$，存在 $c_{\lambda} \in \mathfrak{g}$ 满足 $(\operatorname{ad} b_{\lambda})^p = \operatorname{ad} c_{\lambda}$；若如此，则存在唯一一个 $p$ -映射 $x \mapsto x^{[p]}$ 满足 $b_{\lambda}^{[p]} = c_{\lambda}$ 对所有 $\lambda$。

## 解答

写 $c(x)=x^p-\phi(x)\in U$。因为 $U$ 由 $\mathfrak g$ 与 $1$ 生成，$c(x)$ 为中心元等价于 $\operatorname{ad}(c(x))$ 在 $\mathfrak g$ 上为零。应用第 1 节第 19 题，结合 $\mathfrak g\hookrightarrow U$ 的单射性，这恰是 $\operatorname{ad}\phi(x)=(\operatorname{ad}x)^p$。同一题的和式公式说明 $c(x+y)-c(x)-c(y)=0$ 恰与 $\phi$ 的 $p$-和式公理等价，而 $c(\lambda x)=\lambda^p c(x)$ 恰与齐次公理等价。由此得第一项，无须对 $\phi$ 先假设可加性。

若存在 $p$-映射，取 $c_\lambda=b_\lambda^{[p]}$ 即满足条件。反过来，给定所述 $c_\lambda$，有 $b_\lambda^p-c_\lambda\in Z(U)$。唯一 Frobenius 半线性地延拓 $b_\lambda\mapsto b_\lambda^p-c_\lambda$ 得 $c:\mathfrak g\to Z(U)$。对 $x=\sum_\lambda a_\lambda b_\lambda$，反复应用 Jacobson 公式可知 $x^p-\sum_\lambda a_\lambda^p b_\lambda^p\in\mathfrak g$，故 $\phi(x)=x^p-c(x)$ 取值于 $\mathfrak g$。由第一项它是 $p$-映射，且在基上有指定值；半线性映射 $c$ 的唯一性给出 $\phi$ 的唯一性。

---

## 题面

设 L 是 K 的一个循环扩张（伽罗瓦群为 G），并设 $\sigma$ 是 G 的一个生成元。习题 10 给出一个典范同构 $\mathrm{Br}(\mathrm{L}/\mathrm{K}) \to \mathrm{K}^{*}/\mathrm{N}_{\mathrm{L}/\mathrm{K}}(\mathrm{L}^{*})$，我们现在来明显地构造它的逆。

设 $\theta \in \mathrm{K}^*$，并设 $c_{\theta} \in \mathrm{Z}^{2}(\mathrm{G}, \mathrm{L}^{*})$ 是由 $c_{\theta}(\sigma^{p}, \sigma^{q}) = \theta^{\varepsilon(p,q)}$ 定义的元素（习题 9, $c$ )）。证明交叉乘积 A[ $\mathcal{E}$ , L]（L 与扩张 $\mathcal{E}$（同 $c_{\theta}$ 相伴的）的）同构于 K-代数 L[X] $_{\sigma}$（VIII, 第 11 页）关于由中心元素 X $^{n}$ - $\theta$ 生成的（双边）理想所得的商。A $_{\theta}$ 在 Br(L/K) 中的类通过上面定义的同构对应于 $\theta$ 的类（ $\text{mod } \mathrm{N}_{\mathrm{L/K}}(\mathrm{L}^{*})$ ）。

## 解答

在交叉乘积中取 $u=u_\sigma$。定义给 $ua=\sigma(a)u$（$a\in L$），且 $u^q=u_{\sigma^q}$ 对 $0\le q<n$ 成立；唯有越过 $n$ 时出现因子 $\theta$，故 $u^n=\theta$。送 $X$ 到 $u$ 的映射因此从 $L[X]_\sigma$ 通过 $X^n-\theta$ 的理想下沉。商以 $1,X,\ldots,X^{n-1}$ 为左 $L$-基（按首一关系除法），在像中对应交叉乘积的基，所以是同构。$X^n-\theta$ 中心性来自 $\sigma^n=1$、$\theta\in K$。正文 $\Phi$ 将其 Brauer 类送到 $[c_\theta]$，习题 9 在生成元上求值为 $\theta$ 的范数剩余类。若改用习题 7 的矩阵边界约定 $\delta=-\Phi$，则对应逆类；要得到题述逆构造，采用正文约定。

---

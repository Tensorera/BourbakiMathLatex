## 题面

**第 7 题**

设 $\tau : \mathrm{G} \to \mathbf{SO}(n, \mathbf{R})$ 是 $\mathrm{G}$ 的一个实酉表示；用 $\varphi : \mathbf{Spin}(n, \mathbf{R}) \to \mathbf{SO}(n, \mathbf{R})$ 表示典则二重覆盖。于是称 $\tau$ 为旋量的，若存在一个态射 $\tilde{\tau} : \mathrm{G} \to \mathbf{Spin}(n, \mathbf{R})$ 使 $\varphi \circ \tilde{\tau} = \tau$。

**a)** 设 $\Sigma$ 是 $\mathrm{P}(\mathrm{T},\tau)$ 的一个满足 $\Sigma\cup(-\Sigma)=\mathrm{P}(\mathrm{T},\tau)$ 与 $\Sigma\cap(-\Sigma)=\varnothing$ 的子集；用 $\omega_{\Sigma}$ 表示 $\Sigma$ 的诸元素之和。类 $\varpi$（$\omega_{\Sigma}$ 在 $\mathrm{X}(\mathrm{T})/2\mathrm{X}(\mathrm{T})$ 中的）不依赖于 $\Sigma$ 的选取。证明 $\tau$ 是旋量的当且仅当 $\varpi=0$。

**b)** 证明 $\rho \in \mathrm{X}(\mathrm{T})$ 当且仅当伴随表示是旋量的。

## 解答

**a)** 应把 $P(T,\tau)$ 解释为非零权的多重集，逐对计重数，零权直接忽略。$T$ 在实表示空间上分解为平凡实线以及定向旋转平面，后者的角度字符为选取的 $\lambda\in\Sigma$。对任一余字符回路 $\gamma$，这些平面的绕转数为 $\langle\lambda,\gamma\rangle$，在 $\mathrm{SO}$ 的二重自旋覆盖中的终点符号是 $(-1)^{\sum_\lambda\langle\lambda,\gamma\rangle}$，因为每次 $2\pi$ 旋转抬升到 $-1$。改一对符号只改和一个二倍权，故类独立。$T\to G$ 在 $\pi_1$ 上满射，因此所有回路抬升闭合恰当该和在 $2X(T)$。覆盖提升若存在，取单位元开头，唯一性又使它保乘法。$\mathrm{SO}(2)$ 情形同样是圆的倍角覆盖。

若只用不同权的集合，结论不成立。例如圆同时在两个平面各旋转一圈，绕数合计为偶，虽单个不同字符的和为奇。

**b)** 伴随表示的非零权就是根，各一重。取正根，和为 $2\rho$，所以提升当且仅当 $2\rho\in2X(T)$，即 $\rho\in X(T)$。

---

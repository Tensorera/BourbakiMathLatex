## 题面

设 E 是一个复 Hausdorff 局部凸空间，$E_{0}$ 是 E 的底实局部凸空间，并设 $E^{\prime}$ 与 $E_{0}^{\prime}$ 分别是 E 与 $E_{0}$ 的对偶。证明由 $f \mapsto Rf$ 给出的、从 $E^{\prime}$ 到 $E_{0}^{\prime}$ 上的典范 R-线性映射对于 $E^{\prime}$ 与 $E_{0}^{\prime}$ 上的 S-拓扑是一个同胚，其中 S 是 E 的有界子集构成的任意一个集合。由此推出从双对偶 $E^{\prime\prime}$ 到双对偶 $E_{0}^{\prime\prime}$ 上的典范 R-线性映射的定义，该映射对于弱拓扑 $\sigma(E^{\prime\prime}, E^{\prime})$ 与 $\sigma(E_{0}^{\prime\prime}, E_{0}^{\prime})$ ，同样对于强拓扑 $\beta(E^{\prime\prime}, E^{\prime})$ 与 $\beta(E_{0}^{\prime\prime}, E_{0}^{\prime})$ ，都是一个同胚；在这个映射下，E（视为嵌入于 $E^{\prime\prime}$ 中）变换为 $E_{0}$（视为嵌入于 $E_{0}^{\prime\prime}$ 中）。

## 解答

令 $J(f)=\operatorname{Re}f$。它是实线性双射，逆式为 $J^{-1}(u)(x)=u(x)-i\,u(ix)$。对每个 $S\subset E$ 有
$$
p_S(Jf)\le p_S(f)\le p_S(Jf)+p_{iS}(Jf).
$$
因此当 $\mathfrak S$ 中各 $iS$ 对同一拓扑的半范数可控时，例如 $\mathfrak S$ 的成员为复均衡集，或 $\mathfrak S$ 对乘 $i$ 稳定，$J$ 确为 $\mathfrak S$ 拓扑的同胚。原题的“任意”$\mathfrak S$ 缺此条件：取 $E=\mathbb C,\mathfrak S=\{\{1\}\}$，$f(z)=iz$ 给 $p_{\{1\}}(Jf)=0$、$p_{\{1\}}(f)=1$，所得两拓扑不同。可通用的修正是把实一侧的测试族增补为 $\mathfrak S\cup i\mathfrak S$，或在两侧均使用复均衡包。

在弱拓扑中所有单点都用于检验，在强拓扑中所有有界集都用于检验，这两种情况下均满足上述条件。将复强对偶 $E'_b$ 看成实空间，再对它作同样的取实部和复原过程，并由强拓扑同胚 $J$ 转输，得到典范实线性双射
$$
J_2:E''\longrightarrow E_0'',\qquad
(J_2\Phi)(J f)=\operatorname{Re}\Phi(f).
$$
逐点测试 $f,if$ 给弱拓扑同胚。$J$ 对强拓扑保有界集，而对有界集可同时测试它和其 $i$ 倍，因此同样的不等式给双对偶强拓扑同胚。最后若 $\Phi$ 是 $x$ 的求值，则 $(J_2\Phi)(Jf)=\operatorname{Re}f(x)=(Jf)(x)$，所以典范嵌入对应。

---

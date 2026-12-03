## 题面

设 A 为环 Z/4Z，m 为 A 的理想 2Z/4Z，E 为 A-模

A/m。证明典范映射 $E^{*} \otimes_{A} E \to \operatorname{Hom}_{A}(E, E)$ 既不是单射也不是满射。同样的结论适用于典范映射

$$
\mathbf {E} \otimes_ {\mathbf {A}} \mathbf {E} \rightarrow \operatorname{Hom} _ {\mathbf {A}} (\mathbf {E} ^ {*}, \mathbf {E})
$$

以及典范映射 $\mathbf{E}^{*}\otimes_{\mathbf{A}}\mathbf{E}^{*}\to (\mathbf{E}\otimes_{\mathbf{A}}\mathbf{E})^{*}$ .

## 解答

$E=A/\mathfrak m$ 和 $E^*$ 都同构于二元模。具体地，线性形式由 $1+\mathfrak m$ 的像决定，允许的像恰是 $\operatorname{Ann}_A(\mathfrak m)=\mathfrak m$，所以 $E^*\simeq\mathfrak m\simeq E$。又 $E\otimes_A E\simeq E$，故三个源都非零。三个目标也均非零，分别由 $E,E^*$ 的同构和 $(E\otimes E)^*\simeq E^*$ 得知。

第一映射将 $f\otimes x$ 送到 $y\mapsto f(y)x$，第二映射对应 $x\otimes y\mapsto(f\mapsto f(x)y)$。线性形式的值在 $\mathfrak m$ 中，作用在 $E$ 上为零，故两映射均为零。第三个映射的值由两个线性形式的值相乘得到，而 $\mathfrak m^2=0$，故也是零映射。因此三者都不单且不满。

---

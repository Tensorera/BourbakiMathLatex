## 题面

设 $\mathbf{T}$ 与 $\mathbf{X}$ 为两个局部紧空间，$\mu$ 为一个测度 $\geqslant 0$，定义在 $\mathbf{T}$ 上，$\Lambda : t \mapsto \lambda_t$ 为一个 $\mu$ -适宜映射，把 $\mathbf{T}$ 映入 $\mathcal{M}_+(X)$，$g$ 为关于测度 $\nu = \int \lambda_t d\mu(t)$ 局部可积的函数。试给出一个例子说明：若 $\mathbf{X}$ 不是无穷远处可数的，则 $g$ 可能不是局部 $\lambda_t$ -可积的，无论 $t$ 取何值（参见 §3, 习题 4）。

## 解答

取 §3 第 4 题的核：参数 \(T=[0,1]\) 带 Lebesgue 测度，令 \(X_0=[0,1]_{\rm usual}\times[0,1]_{\rm disc}\)，\(\nu_0\) 为 Lebesgue 与计数测度的积，目标空间 \(X=[0,1]\times X_0\)。令 \(\lambda_t=\varepsilon_t\otimes\nu_0\)，则核淡连续、\(\mu\)-适宜，其积分为 \(\nu=\mu\otimes\nu_0\)。令 \(H\subset[0,1]\) 为 Lebesgue 不可测集，取
\[
 g(t_1,t_2,t_3)=1_{\{t_1=t_3,\ t_2\in H\}}.
\]
按该题，\(g\) 局部 \(\nu\)-可忽略，因而局部 \(\nu\)-可积；但对每个 \(t\)，在紧线段 \(\{t\}\times[0,1]\times\{t\}\) 上，关于 \(\lambda_t\) 的限制正是 Lebesgue 测度下的 \(1_H\)，故 \(g\) 甚至不 \(\lambda_t\)-可测。\(X\) 有不可数个开闭分支，而每个紧集只交有限个分支，所以并非在无穷远处可数。

---

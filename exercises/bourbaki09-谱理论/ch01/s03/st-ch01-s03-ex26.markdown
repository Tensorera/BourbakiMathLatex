## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 X 为紧拓扑空间，E 为复 Banach 空间，其范数记作 $\|\cdot\|_{E}$。用 $\mathcal{C}(X,E)$ 表示从 X 到 E 中的连续函数所成的复向量空间。

**a)** 赋以范数

$$
\| f \| = \sup _ {x \in \mathrm{X}} \| f (x) \| _ {\mathrm{E}},
$$

空间 $\mathcal{C}(\mathrm{X},\mathrm{E})$ 是一个 Banach 空间。

**b)** 设 B 为 $\mathcal{C}(\mathrm{X},\mathrm{E})$ 的由函数 $x\mapsto f(x)y$（其中 $f\in \mathcal{C}(\mathrm{X})$、$y\in \mathrm{E}$）生成的向量子空间。证明 B 在 $\mathcal{C}(\mathrm{X},\mathrm{E})$ 中稠密。

在以下内容中，我们考虑一个交换 Banach 代数 A。

**c)** 赋以乘法 $(fg)(x) = f(x)g(x)$（对一切 $x\in \mathrm{X}$），Banach 空间 $\mathcal{C}(\mathrm{X},\mathrm{A})$ 是一个交换 Banach 代数。

**d)** 每个特征标 $\chi\in\mathsf{X}(\mathcal{C}(\mathrm{X},\mathrm{A}))$ 都具有形式 $f\mapsto\widetilde{\chi}(f(x))$，其中 $\widetilde{\chi}\in\mathsf{X}(\mathrm{A})$ 且 $x\in\mathrm{X}$。（先处理 A 幺且 $\|1\|=1$ 的情形；考虑 $\chi$ 在 $\mathcal{C}(\mathrm{X})\cdot1$ 上的限制，以及它在同态 $\mathrm{A}\to\mathcal{C}(\mathrm{X},\mathrm{A})$ 的像上的限制，该同态把 $a$ 映为常值函数 $x\mapsto a$。）

**e)** 从 $\mathsf{X}(\mathrm{A})\times \mathrm{X}$ 到 $\mathsf{X}(\mathcal{C}(\mathrm{X},\mathrm{A}))$ 中的、把 $(\widetilde{\chi},x)$ 对应到特征标 $f\mapsto \widetilde{\chi} (f(x))$ 的映射是一个同胚。

## 解答

a) 一致 Cauchy 函数列的逐点极限存在于 Banach 空间 E，且一致收敛，所以极限连续，给完备性。b) 用 $f$ 的连续性和紧性取有限开覆盖，使各块上函数值距预选 $y_i$ 不超过 $\epsilon$。取从属于此覆盖的单位分解 $\varphi_i$，则 $\sum\varphi_i y_i$ 一致近似 $f$。

c) 点态乘法保持连续函数且 $\|fg\|_\infty\le\|f\|_\infty\|g\|_\infty$，由 a) 完备。

d) 先设 A 含幺。字符限制到 $C(X)1_A$ 为点评价，限制到常值 A 给 $\widetilde\chi$。乘法性说明在单项 $\varphi a$ 上的值为 $\varphi(x)\widetilde\chi(a)$，由 b) 及连续性得到所有函数上的公式。非幺时 $C(X,A)$ 是 $C(X,\widetilde A)$ 的理想；由 §1 习题 4，任一非零字符唯一延拓至后者，再限制回去，所得 $\widetilde\chi$ 在 A 上须非零。

e) 所给映射双射。它连续：当 $(\widetilde\chi_i,x_i)\to(\widetilde\chi,x)$，先用范数 $\le1$ 把 $f(x_i)$ 换为 $f(x)$，再用逐点收敛。逆映射的一坐标由在常值函数上评价连续；在任一 $\widetilde\chi(a)\ne0$ 的邻域，另一坐标由 $\chi(\varphi a)/\widetilde\chi(a)=\varphi(x)$ 对全部 $\varphi\in C(X)$ 得到，因而亦连续。

---

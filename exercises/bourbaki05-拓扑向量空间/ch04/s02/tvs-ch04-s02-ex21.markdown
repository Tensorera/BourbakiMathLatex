## 题面

设 E 是一个 Banach 空间，$E'$ 是它的对偶，B 是 E 中的单位球，$B_{r}'$ 是 $E'$ 中以 0 为中心、半径为 r 的闭球。

**a)** 设 $M_{1}^{\prime}$ ，$M_{2}^{\prime}$ 是 $E^{\prime}$ 的两个向量子空间，它们对于弱拓扑 $\sigma(\mathrm{E}^{\prime}, \mathrm{E})$ 都是处处稠密的。要使 $\sigma(\mathrm{E}, \mathrm{M}_{1}^{\prime})$ 与 $\sigma(\mathrm{E}, \mathrm{M}_{2}^{\prime})$ 在 B 上诱导的拓扑相同，必须且只需 $M_{1}^{\prime}$ 与 $M_{2}^{\prime}$ 在 $E^{\prime}$ 中的强闭包相同。

**b)** 设 $M'$ 是 $E'$ 的一个对于 $\sigma(E', E)$ 处处稠密的向量子空间；用 $\mathbf{M}'^{(1)}$ 表示 $M' \cap B_{1}'$ 在 $E'$ 中对于拓扑 $\sigma(E', E)$ 的闭包所生成的向量子空间。要使 $\mathbf{M}'^{(1)} = E'$ ，必须且只需 $M' \cap B_{1}'$ 的弱闭包包含一个球 $B_{r}'$ ，其中 r > 0（利用 $E'$ 对于强拓扑是桶型的这一事实）。

**c)** 设 $r$ 是这样的数 $t$ 的上确界：$\mathbf{M}' \cap \mathbf{B}_1'$ 的弱闭包包含一个球 $\mathbf{B}_t'$ ；称数 $r$ 为 $\mathbf{M}'$ 的特征数。证明：$r$ 是诸数 $\sup_{x' \in \mathbf{M}' \cap \mathbf{B}_1'} |\langle x, x' \rangle| / \| x\|$ 的下确界，其中 $x$ 取遍所有 $\neq 0$ 且含于 $E$ 的点（利用 Hahn-Banach 定理）。

**d)** 证明：$1 / r$ 是 $\| x\|$ 的上确界，其中 $x$ 取遍 B 在 E 中对于拓扑 $\sigma (\mathrm{E},\mathbf{M}^{\prime})$ 的闭包（利用 $c$ ) 与 Hahn-Banach 定理）。

**e)** 设 $M^{\prime\circ}$ 是 $M^{\prime}$ 在 $E^{\prime\prime}$ 中的正交；证明：$r = \inf(\|x + z^{\prime\prime}\|/\|x\|)$ ，其中 $z^{\prime\prime}$ 取遍 $M^{\prime\circ}$ ，x 取遍 E 中非零的点（利用 c) 与 Hahn-Banach 定理）。由此推出：要使 $\mathbf{M}^{\prime(1)} = \mathbf{E}^{\prime}$ ，必须且只需 $E + M^{\prime\circ}$ 在 $E^{\prime\prime}$ 中是强闭的（利用 I, 第 17 页的 Banach 定理）。

$f$ ) 设 $\mathbf{A} = \mathbf{N}\times \mathbf{N}$ ，$\mathrm{E} = \overline{\mathcal{K}(\mathbf{A})}$ （参见 IV, 第 54 页, exerc. 14）。在空间 $\mathrm{E}'' = \ell^{\infty}(\mathrm{A})$ 中，设 $\mathrm{P}$ 是由所有这样的点 $x = (x_{ij})$ 组成的向量子空间：$x_{ij} = x_{0j} / (j + 1)$ 对所有 $i\geqslant 0$ 。证明：$\mathbf{P} = \mathbf{M}'^{\circ}$ ，其中 $\mathbf{M}'$ 是 $\mathrm{E}'$ 的一个（对于 $\sigma (\mathrm{E}',\mathrm{E}))$ 处处稠密的向量子空间，但 $\mathrm{E} + \mathrm{M}'^{\circ} = \mathrm{E} + \mathrm{P}$ 在 $\mathrm{E}''$ 中不是强闭的；由此推出 $\mathbf{M}'$ 的特征数为 0。

## 解答

**(a)** 若强闭包相同，则两边每个坐标泛函可在 $B$ 上用另一边的坐标一致逼近，故两个相对拓扑相同。反向取 $u\in M_2'$。由于它在 $B$ 上对 $\sigma(E,M_1')$ 连续，给 $\varepsilon>0$，有有限个 $v_1,\ldots,v_m\in M_1'$ 使 $|u|\le\varepsilon$ 在 $B\cap\bigcap_i\ker v_i$ 上成立。Hahn–Banach 把 $u$ 在这个共核子空间上的限制按同范数延拓回 $E$，得 $u$ 到 $\operatorname{span}\{v_i\}$ 的距离至多 $\varepsilon$。故 $M_2'\subset\overline{M_1'}$，交换两者即得所求。

**(b)** 写 $D=\overline{M'\cap B_1'}^{\,\sigma(E',E)}$。它为闭绝对凸集，其张成等于 $\bigcup_{n\ge1}nD$。若该张成是 $E'$，则 $D$ 是 Banach 空间 $E'$ 中的桶，故含正半径球；反向显然。

**(c)** 双极定理说明 $D$ 由不等式 $|u(x)|\le p(x)$（对所有 $x\in E$）刻画，其中 $p(x)=\sup_{u\in M'\cap B_1'}|u(x)|$。由 $\sup_{u\in B_t'}|u(x)|=t\|x\|$，有 $B_t'\subset D$ 当且仅当 $t\|x\|\le p(x)$ 对所有 $x$ 成立。取上确界得公式。

**(d)** 在 $E,M'$ 的配对下，$B$ 的极集是 $M'\cap B_1'$，所以 $B$ 的所求闭包由 $p(x)\le1$ 定义。由于 $M'$ 分离点，$p(x)>0$ 对 $x\ne0$。按比例放大各 $x\ne0$ 到 $p(x)=1$，得范数上确界为 $\sup_{x\ne0}\|x\|/p(x)=1/r$，约定 $1/0=+\infty$。

**(e)** 将 $x$ 视作 $E'$ 上的求值泛函。其限制到 $M'$ 的范数就是 $p(x)$，Hahn–Banach 给
$$
p(x)=\inf_{z\in M'^\circ}\|x+z\|.
$$
于是得 $r$ 的公式。映射 $T:E\to E''/M'^\circ$ 连续单射，因为 $M'$ 分离点。其像闭当且仅当它在范数上有正下界：一个方向由完备性，另一个方向由 Banach 逆映射定理。其像闭又等价于逆像 $E+M'^\circ$ 闭。结合 (b)，所求即 $r>0$。

**(f)** 原公式应要求 $i\ge1$，而行 $i=0$ 用作自由参数。若包含 $i=0$，则所有 $j>0$ 的列皆为零，$P$ 只剩常值的第 $0$ 列这一维，故 $E+P$ 闭，原结论不成立。用修正的范围时，逐坐标等式说明 $P$ 弱星闭，故 $P=M'^\circ$，其中 $M'\subset\ell^1(A)$ 为其消灭子。$P\cap E=\{0\}$，因为任一非零的第 $0$ 行坐标会在相应列的所有正行上产生相同非零值。因此 $M'$ 在 $\sigma(E',E)$ 稠密。取 $x^{(j)}=e_{0j}\in E$，并取 $z^{(j)}\in P$ 使第 $0$ 行为 $-e_j$，则 $\|x^{(j)}\|=1$，而 $\|x^{(j)}+z^{(j)}\|=1/(j+1)\to0$。所以 (e) 给 $r=0$，且 $E+P$ 不强闭。

---

## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 是巴拿赫空间。我们称 E 具有度量逼近性质，如果 E 的恒同映射属于范数 $\leqslant 1$ 的元素（$\mathcal{L}^{\mathrm{f}}(\mathrm{E})$ 中的）组成的集合在赋有紧收敛拓扑的空间 $\mathcal{L}(\mathrm{E})$ 中的闭包。

证明下列性质等价：

**(i)** 空间 E 具有度量逼近性质；

**(ii)** $\mathcal{L}(\mathrm{E})$ 的单位球是范数 $\leqslant 1$ 的元素（$\mathcal{L}^{\mathrm{f}}(\mathrm{E})$ 中的）组成的集合对于紧收敛拓扑的闭包；

**(iii)** 对每个巴拿赫空间 F，$\mathcal{L}(\mathrm{E};\mathrm{F})$ 的单位球是范数 $\leqslant 1$ 的元素（$\mathcal{L}^{\mathrm{f}}(\mathrm{E};\mathrm{F})$ 中的）组成的集合对于紧收敛拓扑的闭包；

**(iv)** 对每个巴拿赫空间 F，$\mathcal{L}(\mathrm{F};\mathrm{E})$ 的单位球是范数 $\leqslant 1$ 的元素（$\mathcal{L}^{\mathrm{f}}(\mathrm{F};\mathrm{E})$ 中的）组成的集合对于紧收敛拓扑的闭包。

## 解答

**(i) 蕴含 (iii)、(iv)。** 令 $S_i:E\to E$ 为范数至多 $1$ 的有限秩逼近网，在 $E$ 的紧集上一致趋于恒等。给 $\|T\|\le1$、$T:E\to F$，则 $TS_i$ 有限秩且范数至多 $1$，在每个紧集上一致趋于 $T$。给 $\|T\|\le1$、$T:F\to E$，则 $S_iT$ 同样有限秩且范数至多 $1$；它在每个 $F$ 的紧集上一致趋于 $T$，因为其 $T$ 像在 $E$ 中紧。任一算子空间的单位球对逐点收敛闭，从而对紧收敛也闭，故两处均得到恰好所说的闭包。

**其余蕴含。** 在 (iii) 或 (iv) 中取 $F=E$ 给出 (ii)，而 (ii) 用于恒等给出 (i)。

---

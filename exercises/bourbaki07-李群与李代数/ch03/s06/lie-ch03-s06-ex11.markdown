## 题面

**第 11 题**

设 E 是 $\mathbf{C}$ 上的完备可赋范空间, $v \in \mathcal{L}(\mathrm{E})$, 且 $g = \exp(v)$. 假设 $\operatorname{Sp}(v) \cap 2i\pi(\mathbf{Z} - \{0\}) = \emptyset$. 令 $\mathrm{E}_1, \mathrm{E}_2$ 为 E 的在 v 下不变的闭向量子空间, 且 $v$$\mathrm{E}_2 \subset \mathrm{E}_1$. 假设由 g 在 $\mathrm{E}_1 / \mathrm{E}_2$ 上导出的自同构是恒等映射. 则 $g$$v(\mathrm{E}_1) \subset \mathrm{E}_2$.

## 解答

按题给环境谱的假设，结论在无限维情形不成立。取 $E=L^2(\mathbf T)$，令 $U$ 为乘以 $z$ 的双侧酉移位，$v=2\pi i\,I+U$。此时 $\operatorname{Sp}(v)=2\pi i+\mathbf T$，与 $2\pi i(\mathbb Z\setminus\{0\})$ 不交。令 $E_1$ 为由 $1,z,z^2,\ldots$ 闭张成的 Hardy 子空间，$E_2=zE_1$。两者均在 $v$ 下不变，但在一维商 $E_1/E_2$ 上，$U$ 诱导零，故 $v$ 诱导倍乘 $2\pi i$。因此 $g=\exp v$ 在商上确是恒等，然而 $v(1)=2\pi i+z\notin E_2$。

成立的版本是对诱导的算子 $\bar v$ 的谱作这个避开条件（在有限维中它的谱自动包含于环境谱）。在商上令 $h(z)=(e^z-1)/z$，取 $h(0)=1$。$h$ 的零点恰为该非零格点，由谱映射定理，若 $\operatorname{Sp}(\bar v)$ 避开它们，则 $h(\bar v)$ 可逆。于是 $0=e^{\bar v}-1=\bar v h(\bar v)$ 推出 $\bar v=0$，也就是所求包含。

---

## 题面

设 $\mathbf{E}$ 与 $\mathbf{F}$ 是域 $\mathbf{K}$ 的两个在 $\mathbf{K}$ 上线性不相交的超越扩张。证明 $\mathbf{K}(\mathbf{E} \cup \mathbf{F})$ 异于环 $\mathbf{C}$ （同构于 $\mathbf{E} \otimes_{\mathbf{K}} \mathbf{F}$ ，由 $\mathbf{E} \cup \mathbf{F}$ 生成的）。（归结为 $\mathbf{E}$ 与 $\mathbf{F}$ 在 $\mathbf{K}$ 上的超越次数都等于 1 的情形；若 $x \in \mathbf{E}$ 与 $y \in \mathbf{F}$ 在 $\mathbf{K}$ 上是超越的，证明我们不可能有 $(x + y)^{-1} \in \mathbf{C}$ ；用反证法论证，证明在相反的情形，若 $p$ 是 $\mathbf{K}$ 的特征指数，则将存在整数 $r \geqslant 0$ 使得 $(x + y)^{-p^r}$ 属于 $\mathbf{C}$ 的由 $\mathbf{K}(x) \cup \mathbf{K}(y)$ 生成的子环。）

## 解答

取 $x\in E$、$y\in F$ 分别在 $K$ 上超越。由线性不相交，乘法把 $E\otimes_K F$ 注入复合域，并以 $C$ 为像。记
$$
D=K(x)\otimes_K K(y).
$$
取含 $1$ 的 $K(x)$-基和 $K(y)$-基，分别为 $E$ 与 $F$ 的基。将两直和作张量积可见 $E\otimes_K F$ 作为 $D$-模是自由的，基由两边基元素的张量构成，其中一个是 $1\otimes1$。如果 $x\otimes1+1\otimes y$ 在 $E\otimes_K F$ 中有逆，将乘积等式在 $1\otimes1$ 的坐标上比较，就会得到它在 $D$ 中已有逆。这也给出题示归约，且不必取特征幂。

然而 $D$ 有一个到 $K(x)$ 的单位环同态，把第一因子保持不变，在第二因子送 $y\mapsto-x$。由于 $x$ 超越，对任何非零分母这个代入都非零，故映射定义良好。它把 $x\otimes1+1\otimes y$ 送到零，所以该元素在 $D$ 中不可逆。因此 $(x+y)^{-1}\notin C$，而它属于复合域。

---

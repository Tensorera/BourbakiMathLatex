## 题面

**第 1 题**

设 $\Gamma \subset \mathbf{N}$ 为 $\mathbf{N}$ 的子幺半群，使得 $\mathbf{N} - \Gamma$ 是有限集。设 $(a_1, \ldots, a_r)$（其中 $0 < a_1 < \cdots < a_r$）为 $\Gamma$ 的极小生成元系，且 $k$ 为一个域。置 $\mathbf{A} = k[\Gamma]$。

**a)** 证明 A 同构于 $k[\mathbf{T}]$ 中由 $\mathbf{T}^{a_1}$、$\ldots$、$\mathbf{T}^{a_r}$ 生成的 k-子代数。

**b)** 设 m 为由 $T^{a_{1}}$、$\ldots$、$T^{a_{r}}$ 生成的 A 的极大理想；设 $A_{m}$ 为 A 在 m 处的局部环，并置 $q = mA_{m}$。证明有 $\dim_{k}q/q^{2} = r$ 及 $e_{q}(A_{m}) = a_{1}$。

## 解答

**a)** 定义 $k[\Gamma]\to k[T]$ 将幺半群的基元 $[\gamma]$ 送到 $T^\gamma$，乘法由指数加法给出，单射来自各不同幂线性无关。$\Gamma$ 由 $a_i$ 生成，故像正是所述子代数。

**b)** 极大理想 $\mathfrak m$ 的平方由所有能写成两个正的 $\Gamma$ 元素之和的指数所张成。剩余的正指数恰为最小生成元 $a_i$，所以它们的单项式类给 $\mathfrak m/\mathfrak m^2$ 的基，局部化后仍如此。

设 $u=T^{a_1}$。在模 $a_1$ 的每个剩余类中取 $\Gamma$ 的最小代表；由余集有限它们都存在，且该类的全部元素由该代表加 $a_1\mathbf N$ 得到。因此 $A$ 是秩 $a_1$ 的自由 $k[u]$-模，$A/uA$ 的长度为 $a_1$（支撑只在 $\mathfrak m$）。又各 $T^{a_i}$ 关于 $(u)$ 整，因为 $(T^{a_i})^{a_1}=u^{a_i}\in(u)^{a_1}$；所以 $(u)$ 为 $\mathfrak q$ 的约化，由幂长度比较或习题 19 得两者重数一致。$u$ 是一维整局部环的正则参数，$\ell(A_{\mathfrak m}/u^n)=n\ell(A_{\mathfrak m}/u)$，故重数为 $a_1$。

---

## 题面

**第 10 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

设 $m$ 为一个 $> 0$ 的整数，$\mathbf{S}$ 为分次代数 $k[\mathrm{X}_1, \ldots, \mathrm{X}_m]$，且 $a_1, \ldots, a_m$ 为 $k^*$ 中的元素。设 $\Phi = \sum_{i,j=1}^{m} a_{ij} X_i X_j$ 为一个二次型；置 $\mathrm{D}_i = \frac{\partial}{\partial X_i}$，并置 $\mathrm{D} = \sum_{i,j=1}^{m} b_{ij} \mathrm{D}_i \mathrm{D}_j$，其中 $(b_{ij})$ 是 $(a_{ij})$ 的逆矩阵。

**a)** 证明存在唯一的 $\mathfrak{s}$-模结构，作用在 $\mathbf{S}$ 上，使得 $X_{+}f = \frac{1}{2}\mathrm{D}(f), X_{-}f = \frac{1}{2}\Phi f$，并且 $Hf = -(m / 2 + n)f$（当 $f$ 是次数为 $n$ 的齐次元素时）。b) 置 $\mathrm{A}^n = \mathbf{S}^n \cap \mathrm{Ker}(\mathrm{D})$。证明 $\mathbf{S}^n$ 是 $\Phi^p$、$\mathrm{A}^q$（其中 $2p + q = n$）这些子空间的直和。推出恒等式

$$
\sum_ {n = 0} ^ {\infty} \dim (\mathrm{A} ^ {n}) \mathrm{T} ^ {n} = (1 + \mathrm{T}) / (1 - \mathrm{T}) ^ {m - 1}.
$$

**c)** 若 $f$ 是 $\mathbf{A}^n$ 的非零元素，则 $\varPhi^p f$（$p \geq 0$）构成一个单的 $\mathfrak{s}$-子模的基；该子模属于 $\mathbf{S}$，并同构于习题 2 中的模 $Z\left(-\frac{m}{2} - n\right)$。

**d)** 具体写出 $m = 1$ 和 $m = 2$ 的情形。利用 $m = 3$ 的情形重新得到习题 9 的结果。

## 解答

设 $(a_{ij})$ 为非退化二次型的对称矩阵，$(b_{ij})$ 为其逆。记 $\mathcal N=\sum X_i\partial_{X_i}$。

**a)** Leibniz 法则给 $[D,\Phi]=4\mathcal N+2m$（$\Phi$ 视为乘法算子），并有 $[\mathcal N,D]=-2D$、$[\mathcal N,\Phi]=2\Phi$。所以 $E=D/2,F=\Phi/2,H=-\mathcal N-m/2$ 满足三条 $\mathfrak s$ 关系，并由指定作用显然唯一。

**b)** 若 $f\in A^q$，对上述交换式归纳得
$$
D(\Phi^pf)=2p(2q+m+2p-2)\Phi^{p-1}f\qquad(p\ge1).
$$
所有系数非零。从次数 $0,1$ 起归纳：若 $S^{n-2}$ 有所述分解，则 $D:\Phi S^{n-2}\to S^{n-2}$ 在各已知分支上乘非零纯量，故为同构。于是 $S^n=A^n\oplus\Phi S^{n-2}$，展开即得所需直和。取维数生成函数，得到 $(1-T^2)/(1-T)^m=(1+T)/(1-T)^{m-1}$。

**c)** $f$ 是权 $-m/2-n$ 的最高向量，反复施 $F$ 给各 $\Phi^pf$ 的非零倍。权互异，且 b) 的下降系数对 $p>0$ 从不消失，故与习题 2 的 $Z(-m/2-n)$ 同构且单。

**d)** $m=1$ 时 $A^0=k,A^1=kX_1$，其余零，偶、奇次各由 $\Phi$ 幂及 $\Phi$ 幂乘 $X_1$ 给出。$m=2$ 时可先对角化为 $aX^2+bY^2$。若 $\eta^2=-b/a$，则在分裂域上 $A^n$（$n\ge1$）由 $(X+\eta Y)^n,(X-\eta Y)^n$ 张成。若 $\eta\notin k$，取二者和及差除以 $\eta$ 即给 $k$-基；若已在 $k$ 中直接取这两元。$A^0=k$。在 $m=3$ 取伴随空间与不变型使 $\Phi$ 为比例于习题 9 的 $\Gamma$；$D$ 由反变不变型收缩，与伴随作用交换。$\dim A^n=2n+1$，且 $E^n$ 是调和的最高权 $2n$ 向量（$E$ 是不变型的迷向向量，其同因子收缩为零）。故 $A^n=V(2n)$，分解 $\bigoplus_p\Gamma^p A^{n-2p}$ 重新给出习题 9(a)、(b)，PBW 同样给 (c)。

---

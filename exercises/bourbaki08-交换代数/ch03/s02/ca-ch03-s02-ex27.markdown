## 题面

**第 27 题** ¶

(a) 设 A 为带线性拓扑的交换环。对于 A 的每个乘性子集 S，令 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 表示环 $\mathrm{S}^{-1}\mathrm{A}$ 的 Hausdorff 完备化，其拓扑的 0 的邻域基本系由理想 $\mathrm{S}^{-1}\mathrm{U}_{\lambda}$ 组成，其中 $(\mathrm{U}_{\lambda})$ 是 A 中由 A 的理想组成的 0 的邻域基本系。证明 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 典范同构于环 $\mathrm{S}_{\lambda}^{-1}(\mathrm{A}/\mathrm{U}_{\lambda})$ 的逆极限，其中 $\mathrm{S}_{\lambda}$ 是 S 在 $\mathrm{A}/\mathrm{U}_{\lambda}$ 中的典范像。若 $\hat{\mathrm{A}}$ 是 A 的 Hausdorff 完备化，则 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 典范同构于 $\hat{\mathrm{A}}\{\mathrm{S}'^{-1}\}$，其中 $\mathrm{S}'$ 是 S 在 $\hat{\mathrm{A}}$ 中的典范像。

**(b)** $A\{S^{-1}\}$ 约化为 0 的充要条件是：在 A 中，0 属于 S 的闭包。举出一个 A 是 Hausdorff 且完备、但 $S^{-1}A$ 关于 (a) 中定义的拓扑并非如此的例子。

**(c)** 对于每个连续同态 $u$，它从 $A$ 到完备 Hausdorff 的带线性拓扑环 $B$，若 $u(S)$ 由 $B$ 的可逆元组成，证明 $u = u' \circ j$，其中 $j: A \to A\{S^{-1}\}$ 是典范映射且 $u'$ 连续；此外 $u'$ 唯一确定。

**(d)** 设 $S_{1}$、$S_{2}$ 是 A 的两个乘性子集，$S_{2}^{\prime}$ 是 $S_{2}$ 在 $A\{S^{-1}\}$ 中的典范像；定义 $A\{(S_{1}S_{2})^{-1}\}$ 到 $A\{S_{1}^{-1}\}\{S_{2}'^{-1}\}$ 的典范同构。

**(e)** 设 $\mathfrak{a}$ 为 A 的开理想，$\mathfrak{a}\{\mathrm{S}^{-1}\}$ 为 $\mathrm{S}^{-1}\mathfrak{a}$ 关于 $\mathrm{S}^{-1}\mathrm{A}$ 上诱导拓扑的 Hausdorff 完备化；证明 $\mathfrak{a}\{\mathrm{S}^{-1}\}$ 被典范地识别为 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 的一个开理想，且离散环 $\mathrm{A}\{\mathrm{S}^{-1}\} / \mathfrak{a}\{\mathrm{S}^{-1}\}$ 同构于 $\mathrm{S}^{-1}(\mathrm{A} / \mathfrak{a})$。反之，若 $\mathfrak{a}'$ 是 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 的开理想，则其在 A 中的逆像 $\mathfrak{a}$ 是一个开理想，且 $\mathfrak{a}' = \mathfrak{a}\{\mathrm{S}^{-1}\}$。特别地，映射 $\mathfrak{p} \mapsto \mathfrak{p}\{\mathrm{S}^{-1}\}$ 将 A 中不与 S 相交的开素理想集递增双射到 $\mathrm{A}\{\mathrm{S}^{-1}\}$ 的开素理想集。

**(f)** 设 $p$ 为 $A$ 的开素理想，令 $S = A - p$。证明 $A\{S^{-1}\}$ 是局部环，其剩余域同构于 $A / p$ 的分式域。

**(g)** 对于每个元素 $f \in \mathbf{A}$，令 $\mathbf{A}_{(f)}$ 表示环 $\mathbf{A}\{\mathbf{S}_f^{-1}\}$，其中 $\mathbf{S}_f$ 是由 $f^n$（$n \geqslant 0$）组成的乘性集。若 $f$ 遍历乘性子集 $\mathbf{S}$（属于 $\mathbf{A}$），则 $\mathbf{A}_{(f)}$ 构成一个环的直接系统，其直接极限记为 $\mathbf{A}_{(\mathbf{S})}$（不带任何拓扑）；定义一个典范同态

$$
\mathrm{A} _ {\{\mathrm{S} \}} \rightarrow \mathrm{A} \{\mathrm{S} ^ {- 1} \}.
$$

若 $S = A - p$，其中 $p$ 是 $A$ 的开素理想，证明 $A_{(S)}$ 是局部环，典范同态 $A_{(S)} \to A\{S^{-1}\}$ 是局部同态，且 $A_{(S)}$ 与 $A\{S^{-1}\}$ 的剩余域典范同构（参见第二章，第 3 节，习题 16）。~

**(h)** 假设 A 上的拓扑是某个 A 的理想 m 的 m-进拓扑，A 是 Hausdorff 且完备的，且 $m/m^{2}$ 是有限生成的 (A/m)-模。证明若 $m' = m\{S^{-1}\}$，则 $A' = A\{S^{-1}\}$ 上的拓扑是 $m'$-进拓扑，$m' = mA'$，且 $m'/m'^{2}$ 是有限生成的 $A'/m'$-模（使用第 10 节命题 14）。若 A 是 Noether 环，则 $A'$ 也是 Noether 环。

## 解答

**(a)** 写 $A_S=S^{-1}A$。局部化正合给出 $A_S/S^{-1}U_\lambda\simeq S_\lambda^{-1}(A/U_\lambda)$；第 14 题的完备化公式即给其逆极限。同样，$\hat A$ 以这些 $U_\lambda$ 的闭包为开理想基，相应的离散商仍为 $A/U_\lambda$，所以在 $\hat A$ 中用 $S'$ 作构造给出同一个逆极限。

**(b)** 每一级商投影都满射（已经从 $A_S$ 满射），所以逆极限为零当且仅当各级局部化都为零。后者等价于每个 $U_\lambda$ 都含某个 $s\in S$，正是 $0\in\overline S$。例如 $A=\mathbb Z_p$，$S=\{p^n\}$，则 $S^{-1}A=\mathbb Q_p$ 的诱导拓扑为非分离的最粗拓扑。也可得到分离而不完备的例子：$A=k[[x,y]]$ 用 $x$-进拓扑，取 $S=\{y^n\}$，则 $A_S$ 的级数各系数在 $k((y))$ 中且 $y$ 的分母幂一致有界。$\sum_{i=0}^N x^iy^{-i}$ 是 Cauchy 列，其系数极限无这样的统一界，故不收敛于 $A_S$。

**(c)** 先按局部化泛性质将 $u$ 延至 $A_S$。若目标开理想为 $V$，选 $U_\lambda$ 使 $u(U_\lambda)\subseteq V$，则除以 $u(s)$ 仍留在 $V$，说明延拓连续。再由目标完备分离唯一延拓到 Hausdorff 完备化。延拓为环同态，由连续性及稠密性可验证各环运算。

**(d)** 完备局部化 $A\{(S_1S_2)^{-1}\}$ 与两次完备局部化都满足同一泛性质：从 $A$ 到任一完备分离线性环的连续同态，只要把 $S_1$ 与 $S_2$ 都送到单位，就唯一经该环分解。对两次构造连用 (c) 即得此性质。两者各自的典范映射因此给出相互逆的连续环同构。

**(e)** $\mathfrak a\{S^{-1}\}$ 是 $S^{-1}\mathfrak a$ 在完成环内的闭包；因 $S^{-1}\mathfrak a$ 作为邻域开，闭包就是到离散商 $S^{-1}(A/\mathfrak a)$ 的投影的核，亦开。任一完成环的开理想先在稠密子环 $A_S$ 取逆像，再在 $A$ 取逆像，所得开理想 $\mathfrak a$ 的局部化就是第一步逆像，因为 $S$ 的像都是单位；取闭包便回到原开理想。对于素理想，首个商同构及普通局部化的素谱对应给出所求递增双射。

**(f)** 只取共尾的 $U_\lambda\subseteq\mathfrak p$。相应各级商为局部环 $(A/U_\lambda)_{\mathfrak p/U_\lambda}$，有共同剩余域 $K=\operatorname{Frac}(A/\mathfrak p)$。逆极限中，剩余值非零的元素逐级为单位，逆自动相容；剩余值零则不是单位。到 $K$ 的映射满射，故所求环局部且剩余域为 $K$。

**(g)** 当 $f$ 整除 $fg$ 时，$A_{(fg)}$ 中 $f$ 可逆，所以有连续的转移映射 $A_{(f)}\to A_{(fg)}$；乘积给出共同上界。每个 $A_{(f)}$ 到 $A\{S^{-1}\}$ 的典范映射相容，遂有从直接极限到后者的同态。但在一般线性拓扑下，原题余下的局部性不成立。取无限域 $k$、$A=k[T]$，选互异 $a_0,a_1,\ldots\in k$，以有限个 $(T-a_i)$ 的交为邻域基。令 $\mathfrak p=(T-a_0)$。中国剩余定理给出
$$
\hat A=\prod_{i\ge0}k,\qquad A_{(f)}=\prod_{i:f(a_i)\ne0}k,
$$
过渡映射是删去坐标。$f\in S=A\setminus\mathfrak p$ 的零点在此集合中只有有限个，且不含 $a_0$。故 $\hat A$ 中只在坐标 $0$ 为 $1$ 的幂等元和它的补幂等元，在每个后续阶段仍非零，因而在直接极限中给出非平凡幂等元。直接极限不是局部环，尽管 $A\{S^{-1}\}=k$。

若拓扑由某个开理想 $\mathfrak j\subseteq\mathfrak p$ 的幂定义，则原结论成立。若某 $x$ 在 $A_{(f)}$ 的像在 $K$ 非零，取其模 $\mathfrak j$ 的代表 $\bar a/f^r$，其中 $a\notin\mathfrak p$，在 $A_{(fa)}$ 的模 $\mathfrak j$ 离散商中该代表为单位。到此商的核由拓扑幂零元组成，因为其 $n$ 次幂在模 $\mathfrak j^n$ 为零，所以该单位可由几何级数在 $A_{(fa)}$ 中提升为单位。故直接极限的单位正是剩余值非零者，剩余域确为 $K$，其到 (f) 的环的同态局部。

**(h)** 取 $a_1,\ldots,a_r\in\mathfrak m$ 生成 $\mathfrak m/\mathfrak m^2$。在 $A'=A\{S^{-1}\}$ 记 $U_n$ 为到 $S^{-1}(A/\mathfrak m^n)$ 的核。由 (a) 和局部化正合，$U_n/U_{n+1}\simeq S^{-1}(\mathfrak m^n/\mathfrak m^{n+1})$，且乘法相容。因此分次环由这些 $a_i$ 的一次类生成。对 $x\in U_n$，逐级以这些 $a_i$ 的 $n$ 重乘积乘适当系数消去首项：在 $U_k/U_{k+1}$ 中，系数的类可取在 $U_{k-n}/U_{k-n+1}$。由于 $n$ 重乘积分有限个，修正系数可分别在 $A'$ 内求极限，得到 $U_n=(a_1,\ldots,a_r)^n A'$。于是 $U_1=\mathfrak m A'$，也正是 (e) 的 $\mathfrak m'$，滤过为 $\mathfrak m'$-进，且一次商有限生成。若 $A$ Noether，则 $\operatorname{gr}_{\mathfrak m}A$ 在 Noether 环 $A/\mathfrak m$ 上有限生成，其局部化也是 Noether。利用 $A'$ 的完全分离性与命题 12 的推论，得 $A'$ Noether。

---

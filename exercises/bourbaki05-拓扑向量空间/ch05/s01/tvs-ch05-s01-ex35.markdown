## 题面

\* 用 E 表示维数 $n$ 的实有限维希尔伯特空间，S 是 E 的单位球面，$m$ 是 S 上范数为 1 且在 E 的自同构群下不变的唯一正测度。把 S 看作一个由 $d(x, y) = \operatorname{Arc} \cos \langle x | y \rangle$ 定义距离的度量空间。对每个 $x \in S$ 与 $r \geqslant 0$，用 $\mathbf{B}(x, r)$ 表示 S 中所有满足 $d(x, y) \leqslant r$ 的点 y 组成的集；对 S 的每个子集 A 与每个实数 $r \geqslant 0$，用 $A_r$ 表示 S 中所有满足 $d(x, A) \leqslant r$ 的点 x 组成的集。

**a)** 给定 S 的两个闭子集 A 与 B，用 $\delta(A, B)$ 表示由所有实数 $r \geqslant 0$（满足 $A \subset B_r$ 与 $B \subset A_r$）组成的集的下确界。证明 $\delta$ 是 S 的所有闭子集组成的集 $\mathcal{F}$ 上的一个距离，且 $\mathcal{F}$ 对此距离是紧度量空间。证明映射 $A \mapsto m(A)$（从 $\mathcal{F}$ 到 $\mathbf{R}$ 中）是上半连续的。

**b)** 设 $x_0$ 是 $S$ 中的一点，设 $H$ 是 $E$ 中正交于 $x_0$ 的超平面，$x_1$ 是 $H$ 中的一点，$\gamma$ 是联结 $x_0$ 与 $-x_0$ 且过 $x_1$ 的圆弧，即 $S$ 中所有形如 $x_0 \sin \theta + x_1 \cos \theta$ 的点（$|\theta| \leqslant \pi / 2$）组成的集。对每个 $y \in \gamma$，令 $H_y = H + y$ 与 $S_y = S \cap H_y$；用 $m_y$ 表示 $S_y$ 上范数为 1 的唯一正测度，它在 $E$ 的所有使 $x_0$ 不动的自同构组成的群下不变。

设 A 是 S 的一个闭子集，$\gamma'$ 是 $\gamma$ 中所有使 $A \cap S_{p}$ 非空的点组成的集。对每个 $y \in \gamma'$，存在唯一的实数 $r(y)$，使得 $0 \leqslant r(y) \leqslant \pi$ 且 $m_{y}(A \cap S_{y}) = m_{y}(B(y, r(y)) \cap S_{y})$；用 $s_{\gamma}(A)$ 表示诸集 $B(y, r(y)) \cap S_{y}$（当 y 取遍 $\gamma'$ 时）的并。证明 $s_{\gamma}(A)$ 是闭的，且 $m(A) = m(s_{\gamma}(A))$。

**c)** 对 S 的每个闭子集 A，$r(\mathbf{A})$（由所有实数 $r \geqslant 0$（对之存在 $x \in S$ 满足 $\mathbf{A} \subset \mathbf{B}(x, r)$）组成的集的下确界）称为 A 的半径。用 $\mathbf{M}(\mathbf{A})$ 表示 S 的所有闭子集 C（满足 $m(\mathbf{C}) = m(\mathbf{A})$ 且 $m(\mathbf{C}_{\varepsilon}) \leqslant m(\mathbf{A}_{\varepsilon})$（对每个 $\varepsilon > 0$））组成的集。证明：对 S 的闭子集的每个对 (A, B)，下列条件等价：

**(i)** $m(\mathbf{A}) = m(\mathbf{B})$ 且 $\mathbf{B}$ 形如 $\mathbf{B}(x,r)$（其中 $x\in \mathbf{S}$ 与 $r\geqslant 0$）

**(ii)** $\mathbf{B} \in \mathbf{M}(\mathbf{A})$ 且 $r(\mathbf{B}) \leqslant r(\mathbf{C})$ 对每个子集 $\mathbf{C}$（$\mathbf{A}$ 的，属于 $\mathbf{M}(\mathbf{A})$）成立。（对 $n$ 用归纳法，由 $b$ ) 推出 $s_{\gamma}(\mathbf{A})$ 属于 $\mathbf{M}(\mathbf{A})$，对每个闭子集 $\mathbf{A}$（$\mathbf{S}$ 的）都如此；若 $r > 0$ 满足 $\mathbf{A} \subset \mathbf{B}(x_1, r)$，证明 $\mathbf{B}(x_1, r)$ 在 $\mathbf{S}$ 中的边界上的每个点，凡属于 $s_{\gamma}(\mathbf{A})$ 者，也属于 $\mathbf{A}$。）

## 解答

取 $n\ge2$，且“自同构群”在这里是正交群。以下闭集取非空，空集可另添为孤立点；若定义 $d(x,\varnothing)=+\infty$ 而不另作规定，则题给距离在含空集的空间上不是有限距离。

**a)** 对非空闭集，所给 Hausdorff 距离等于 $\sup_{x\in S}|d(x,A)-d(x,B)|$，故是距离。距离函数族等度连续且有界，若一子列一致收敛，极限是某个非空闭集的距离函数：取各集中的近点、用球面紧性取极限，同时用一致收敛识别该闭集为零点集。Arzelà–Ascoli 因而给紧性。若 $A_j\to A$，对任意 $\varepsilon>0$ 最终 $A_j\subset A_\varepsilon$，故 $\limsup m(A_j)\le m(A_\varepsilon)\downarrow m(A)$。

**b)** $x_1$ 应取为 $H$ 内单位点。设 $n\ge3$，以纬度 $t$ 参数化 $y=\sin t\,x_0+\cos t\,x_1$，并把非极点的切片写为 $\sin t\,x_0+\cos t\,u$（$u$ 在 $H$ 的单位球面）。切片帽的内在角半径 $\rho\in[0,\pi]$ 与切片测度一一对应；若坚持使用题面的环境距离半径，应取实现给定测度的最小半径，因为满切片时环境半径可以再增大，极点时也不唯一。在此约定下，把每个非空切片替为以 $x_1$ 为角中心的闭帽，测度保持。非空纬度的集合紧；离极点时切片可在同一个紧球面上比较，闭性给原切片质量上半连续（把邻近切片放入给定切片的任意开邻域）。于是帽半径上半连续，帽切片的并闭；在极点直接取极限即可。最后用球面纬度积分公式，切片测度相等给全局测度相等。$n=2$ 的切片通常只有两点，此时依质量 $0,1/2,1$ 直接定义相应切片，新旧比较由下面的一维圆周论证取代。

**c)** 先证明球冠使膨胀测度最小。对圆周，闭非空集补集是不交开弧，长度记为 $l_i$。扩大距离 $\varepsilon$ 新增的总长度为 $\sum_i\min(2\varepsilon,l_i)\ge\min(2\varepsilon,\sum_i l_i)$，后者正是一条连通闭弧的增量。再对维数归纳。固定纬度 $u,t$，让 $u$ 处切片膨胀至 $t$ 处；由
$$
\cos d=\sin u\sin t+\cos u\cos t\cos d_{\mathrm{切片}}
$$
可知在切片单位球面上，它给某个固定距离的邻域，或为空，或给整个切片。按低维归纳，邻域的测度至少是相同质量的帽切片作此膨胀的测度。对称化的各个贡献在目标切片上是同心帽，其并的测度就是这些贡献测度的上确界，故不超过未对称化时的并。积分得 $s_\gamma(C)$ 的每个膨胀测度不增。

为从切片结论得到全局球冠，考虑题给 $\mathbf M(A)$。它在 Hausdorff 距离中紧：若 $C_j\to C$，a) 给 $m(C)\ge m(A)$；而 $C_\varepsilon\subset(C_j)_{\varepsilon+\eta}$ 对充分大的 $j$ 成立，令 $\eta\downarrow0$ 得 $m(C_\varepsilon)\le m(A_\varepsilon)$，再令 $\varepsilon\downarrow0$ 得质量等号。固定 $x_1$，在此紧集中最大化 $\int_C (1+x\cdot x_1)\,dm$，上半连续由 a) 同样的闭邻域论证得出。对任意 $x_0\perp x_1$ 用 b) 对称化。每个切片上，关于 $x\cdot x_1$ 的积分在同测度的居中帽上最大（按阈值将帽内外的积分相减），而且除非两集合在该切片几乎处处相同，否则严格增加。故最大者与这些对称化都几乎处处相同。

于是最大者的指标函数在每个固定 $x_1$ 的正交反射下几乎处处不变：给反射的法向量 $v\perp x_1$，取 $x_0$ 同时垂直 $x_1,v$，此反射保持切片及居中帽。反射生成相应的正交群，用 Haar 平均和 Fubini 知指标函数几乎处处只依赖 $x\cdot x_1$。在任一个该种切片分解中，几乎每个切片又是居中帽，所以该单变量函数在每个几乎处处出现的区间 $(-\cos t,\cos t)$ 上是上阈值的指标。可取 $t\to0$，得它在 $(-1,1)$ 上就是上阈值。故最大者与某一球冠几乎处处相等。若质量正，由闭性它包含全球冠，该球冠的膨胀测度从而也不超过 $A$，遂有同质量球冠属于 $\mathbf M(A)$。若质量零取单点，因为任一非空 $A$ 的膨胀都至少含一只同样半径的帽。质量全满则闭集只能是整球面。

最后，若比较的 $C$ 取遍 $\mathbf M(A)$，同质量球冠的半径最小，因为固定半径的帽测度随半径严格递增（在 $[0,\pi]$ 内），而每个紧集都包含于一只达到其最小半径的帽。半径取到此下界的闭集必等于包含它的同质量帽，因为删除任何内部点会失去正质量，边界再由闭性给出。这证 (i) 与 (ii) 的等价。若题面中「$\mathbf A$ 的子集」按字面给 $C\subset A$ 附加限制，则等价不成立：取 $A=B$ 为两只分离小闭帽之并，每个与 $A$ 同质量的闭子集必等于 $A$，故该 (ii) 成立而 (i) 不成立。

---

## 题面

¶ 设 D 是一个体，V 是 D 上一个无限维 c 的右向量空间，A 是环 $\operatorname{End}_{\mathbb{D}}(\mathbb{V})$。

a) 设 u 与 v 是 V 的自同态，满足 $\operatorname{rg}(u) \leqslant \operatorname{rg}(v)$。证明存在 A 的元素 a 与 b，使得 u = avb。

b) 对任一无限基数 $n \leqslant c$，把 V 的秩 &lt; n 的自同态所成的集记作 $A_{n}$。证明 $A_{n}$ 是 A 的一个双边理想，并且 A 的每个异于 $\{0\}$ 与 A 的双边理想都是某个 $A_{n}$（利用 a)）。特别地，有限秩自同态的理想是 A 的最小非零双边理想，而理想 $A_{c} = T$（由秩 &lt; c 的自同态组成）是 A 的异于 A 的最大双边理想。

c) 设 B 是 V 的一个基，U 是 B 上的一个超滤子，它比由 B 的基数 &lt; c 的子集的补集组成的滤子 G 更细。对 U 中每个集 U，用 $e_{U}$ 表示 V 的投影算子，其核由 U 的向量生成，其像由 B-U 的向量生成。用 $a_{U}$ 表示由诸 $e_{U}$（其中 U 取遍 U）生成的 A 的左理想。证明理想 $T + a_{U}$ 异于 A。设 V 是 B 上另一个包含 G 且异于 U 的超滤子。证明我们有 $a_{U} + a_{V} = A$。d) 证明 B 上包含 G 的超滤子所成的集的基数是 $2^{2^{c}}$。（利用一般拓扑，I, §8, 第 135 页习题 6 与一般拓扑，I, §4, 第 126 页习题 5 的论证。注意在后一习题中，X 的每个非空开子集在 F 上的迹与 F 具有相同的基数。）

d) 设 $\operatorname{Card}(\mathrm{D}) \leqslant 2^{\mathfrak{c}}$。由 $d$ 推出，单 $(\mathrm{A} / \mathfrak{T})$-模的类所成的集具有基数 $2^{2^{\mathfrak{c}}}$（参见 VIII, 第 52 页，习题 5, $d$ )）。

$f$ ) 由上述推出，环 A 是本原的但不是拟单的，而环 $\mathrm{A} / \mathfrak{T}$ 是拟单的但不是单的（VIII, 第 120 页，注 2）。

## 解答

**a)** 取单射 $i:\operatorname{im}u\to\operatorname{im}v$ 及 $v$ 在像上的截面 $s$，令 $b=siu$，则 $vb=iu$。把 $i^{-1}$ 延拓到全空间得到 $a$，满足 $avb=u$。

**b)** 秩小于无限基数 $\mathfrak n$ 的算子对有限加法封闭，且乘任意算子不增秩，所以 $A_{\mathfrak n}$ 为双边理想。由 a)，任一非零双边理想含所有秩一算子，进而含所有有限秩算子；若含秩 $\mathfrak c$ 的算子则含 $1$。取任一非零真理想中未出现的最小无限秩 $\mathfrak n$，则由 a) 该理想恰为 $A_{\mathfrak n}$。两个极值结论随之成立。

**c)** $\mathfrak a_{\mathcal U}$ 的任一算子都杀死某个 $U\in\mathcal U$ 的线性包，因在有限和中可以取相关集合之交。若 $1=t+a$，其中 $t\in T,a\in\mathfrak a_{\mathcal U}$，则 $t$ 在这个线性包上恒等。$|U|=\mathfrak c$，因而 $t$ 的秩至少 $\mathfrak c$，矛盾。若 $\mathcal U\ne\mathcal V$，可取 $U\in\mathcal U$ 且 $B\setminus U\in\mathcal V$，由 $e_U+e_{B\setminus U}=1$ 得另一个等式。

**d)** 取基数 $\mathfrak c$ 的集合 $C$，将 $B$ 与三元组 $(F,H,\alpha)$ 的集合识别，其中 $F$ 是 $C$ 的有限子集，$H\subset\mathcal P(F)$，$\alpha\in C$。对每个 $S\subset C$，取子集 $X_S=\{(F,H,\alpha):S\cap F\in H\}$。任取有限多个不同的 $S$，可挑选 $F$ 使诸 $S$ 在 $F$ 上的迹互异。再任选 $H$，可以独立指定三元组属于每个 $X_S$ 或其补集。由于 $\alpha$ 任意，相应的每个有限交都有基数 $\mathfrak c$。故对 $2^{\mathfrak c}$ 个 $X_S$ 各任取自身或补集，再加入共小集滤子，仍具有有限交性质，可以延拓为超滤子。不同取舍给出不同超滤子，所以上界和下界均为 $2^{2^{\mathfrak c}}$。

**e)** 每个 $T+\mathfrak a_{\mathcal U}$ 可扩至极大左理想，且由 c) 各不相同。令 $R=A/T$，同构于一个固定单 $R$-模 $S$ 的循环商的核，至多有 $|S|\le|R|$ 个，因为每个核对应于某个 $r\mapsto rs$ 的映射。由 $|D|\le2^{\mathfrak c}$ 得 $|V|\le2^{\mathfrak c}$、$|A|\le |V|^{\mathfrak c}\le2^{\mathfrak c}$。因此 $2^{2^{\mathfrak c}}$ 个极大左理想至少给出这么多个同构类；所有左理想组成的集合也给出相同上界。

**f)** $A$ 有忠实单模 $V$，故为本原环，而 $T$ 是非零真双边理想。$R$ 由 b) 拟单。把 $V$ 分成可数个维数均为 $\mathfrak c$ 的直和分量，相应正交投影在 $R$ 中均非零，其主左理想形成无限直和，且取各尾部的和得到严格下降链，故 $R$ 不左阿廷。它因而不是本书所称的单环，即简单阿廷环。

---

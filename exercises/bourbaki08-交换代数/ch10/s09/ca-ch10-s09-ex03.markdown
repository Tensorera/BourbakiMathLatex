## 题面

**第 3 题**

设 A 为具有对偶化模 $\Omega$ 的环。

**a)** 为使 $\Omega$ 同构于 A 的一个理想 I，必须且只需 $A_{p}$ 是 Gorenstein 环对 A 的每个极小素理想 $p$ 成立（注意 $\Omega$ 同构于 $\bigoplus \Omega_{p}$ 的一个子模）。

**b)** 当这些条件满足时，证明 I 等于 A 或者高度为 1，且 A/I 是 Gorenstein 环（先计算 A/I 的深度，再计算 A/I-模 $\mathrm{Ext}_{\mathrm{A}}^{1}(\mathrm{A / I,I})$）。

**c)** 证明具有对偶化模的因子分解整环是 Gorenstein 环。

## 解答

**a)** $\Omega$ 局部为极大 Cohen–Macaulay，故其伴随素理想均极小。于是从 $\Omega$ 到总商环 $Q$ 上的模 $Q\otimes_A\Omega$ 的映射单射。总商环是各极小素处的 Artin 局部环 $A_{\mathfrak p}$ 的有限乘积。若这些局部环均 Gorenstein，则 $\Omega_{\mathfrak p}\simeq A_{\mathfrak p}$，从而 $Q\otimes_A\Omega\simeq Q$；取有限组生成元的共同正则分母，就把 $\Omega$ 嵌为 $A$ 的理想 $I$。反之，若 $\Omega\simeq I\subset A$，在极小素处 $\Omega_{\mathfrak p}$ 与 $A_{\mathfrak p}$ 的长度相同，因为前者是 Artin 局部环的 Matlis 模。此处的嵌入必满，故 $A_{\mathfrak p}$ Gorenstein。

**b)** $I$ 含正则元（因为 $IQ=Q$）。在包含 $I$ 的极大素处局部化，记维数为 $d$。由 $0\to I\to A\to A/I\to0$，深度引理给 $\operatorname{depth}(A/I)\ge d-1$，而正则元给 $\dim(A/I)\le d-1$。故 $A/I$ 在这些处是余维一的 Cohen–Macaulay 环。若 $I$ 真，特别有 $\operatorname{ht}I=1$。现在在短正合列上对第二变量固定为 $I$ 作 Ext。由 $\operatorname{End}_A(I)=A$、且 $\operatorname{Hom}_A(A,I)\to\operatorname{End}_A(I)$ 在此识别下是理想嵌入，得到
$$
\operatorname{Ext}_A^1(A/I,I)\simeq A/I.
$$
在各局部环应用换环公式，左端是商的对偶化模，故商为 Gorenstein。

**c)** 因子分解整环的极小素处是域，先把 $\Omega$ 实现为理想 $I$。$A$ 正规，$\Omega$ 满足 $S_2$ 且无挠，故它是秩一自反模，等于分式域中各高度一局部化 $I_{\mathfrak p}$ 的交。各高度一素由素元生成；只有有限多个对应的赋值 $v_{\mathfrak p}(I)$ 非零（取 $I$ 中一个固定的非零元）。令 $b$ 为这些素元按相应赋值作的乘积。则 $I_{\mathfrak p}=bA_{\mathfrak p}$ 对每个高度一素成立，交回来得 $I=bA$。于是 $\Omega\simeq A$。

---

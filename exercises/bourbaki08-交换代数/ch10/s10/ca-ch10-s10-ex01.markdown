## 题面

**第 1 题**

设 A 为环，J 为 A 的理想，M 为 A-模。用 $H_{A,J}(M)$ 或简作 $H_{J}(M)$ 表示分次 A-模 $\varinjlim_{n}\operatorname{Ext}_{A}(A/J^{n},M)$。若 A 是局部 Noether 环，则分次 A-模 $H_{A,m_{A}}(M)$ 与 $H_{A}(M)$ 等同。

**a)** 对 $H_{J}(M)$ 建立与 $H_{A}(M)$ 关于 A-模的同态与正合序列相类似的性质（第 1 节）。

**b)** 对每个 $i \geqslant 1$ 定义同构 $\mathrm{H}_{\mathrm{J}}^{i+1}(\mathrm{M}) \to \varinjlim \operatorname{Ext}_{\mathrm{A}}^{i}(\mathrm{J}^{n}, \mathrm{M})$。

**c)** 假设环 A 是维数 d 的局部 Noether 环，且理想 J 由一个完全割序列 $(x_{1},\ldots,x_{r})$ 生成。构造一个同构

$$
\tau^ {i} (\mathrm{J}; \mathrm{M}): ^ {\prime} \operatorname{Tor} _ {r - i} ^ {\mathrm{A}} (\mathrm{M}, \mathrm{H} _ {\mathrm{J}} ^ {d} (\mathrm{A})) \longrightarrow \mathrm{H} _ {\mathrm{J}} ^ {i} (\mathrm{M})
$$

它推广了第 2 节的同构 $\tau^{i}(\mathrm{M})$；特别地，有 $\mathrm{H}_{\mathrm{J}}^{i}(\mathrm{A}) = 0$ 对 $i > r$ 成立。

**d)** 对 A 的每个包含于 J 中的理想 K，用 $\rho_{\mathrm{K},\mathrm{J}}:\mathrm{H}_{\mathrm{J}}(\mathrm{M})\to \mathrm{H}_{\mathrm{K}}(\mathrm{M})$ 表示由 $\mathrm{A / K^n}$ 到 $\mathrm{A / J^n}$ 的典范映射导出的同态。设 I 为 A 的一个理想；构造 A-模的一个长正合序列

$$
\dots \longrightarrow \mathrm{H} _ {\mathrm{I} +, \mathrm{J}} ^ {i} (\mathrm{M}) \stackrel {\alpha} {\longrightarrow} \mathrm{H} _ {\mathrm{I}} ^ {i} (\mathrm{M}) \oplus \mathrm{H} _ {\mathrm{J}} ^ {i} (\mathrm{M}) \stackrel {\beta} {\longrightarrow} \mathrm{H} _ {\mathrm{I} \cap \mathrm{J}} ^ {i} (\mathrm{M}) \longrightarrow \mathrm{H} _ {\mathrm{I} \mid \mathrm{J}} ^ {i + 1} (\mathrm{M}) \longrightarrow \dots ,
$$

$$
\text {   où   } \alpha (x) = (\rho_ {\mathrm{I,I+J}} (x), \rho_ {\mathrm{J,I+J}} (x)) \text {   et   } \beta (x, y) = \rho_ {\mathrm{I} \cap \mathrm{J}, \mathrm{I}} (x) - \rho_ {\mathrm{I} \cap \mathrm{J}, \mathrm{J}} (y).
$$

## 解答

**a)** $\Gamma_J(M)=\bigcup_n(0:_M J^n)$ 是左正合函子。滤过极限正合，故从内射分解直接得到 $H_J^i=R^i\Gamma_J$。这给函子性、所有短正合列的自然长正合列、内射模上高次消失，以及 $H_J^i(M)$ 为 $J$-幂挠模。最后一条也可由 $J^n$ 零化 $\operatorname{Ext}_A^i(A/J^n,M)$ 看出。两理想的幂族共尾时，这些构造规范相同。

**b)** 从 $0\to J^n\to A\to A/J^n\to0$ 得自然同构 $\operatorname{Ext}^{i}(J^n,M)\simeq\operatorname{Ext}^{i+1}(A/J^n,M)$（$i\ge1$）。对 $J^{n+1}\subseteq J^n$ 的自然性说明这些同构可取极限。

**c)** 题式左侧应使用 $H_J^r(A)$。对 $r<d$，例如 $A=k[[x,y]]$、$J=(x)$、$M=A$，$H_J^d(A)=0$ 而 $H_J^r(A)=A_x/A\ne0$。

由完全割即正则性，$K_\bullet(\mathbf x^n,A)$ 是 $A/(x_1^n,\ldots,x_r^n)$ 的有限自由分解。这些理想与 $J$ 的幂共尾。Koszul 的定向自对偶给
$$
H^i\operatorname{Hom}_A(K_\bullet(\mathbf x^n,A),M)
\simeq\operatorname{Tor}_{r-i}^A(M,A/(x_1^n,\ldots,x_r^n)).
$$
从 $m$ 到 $n$ 的同调化映射在右边由乘 $(x_1\cdots x_r)^{n-m}$ 的商映射给出：逐项自对偶把基指标集合换为补集，其零次映射就是此乘法。取极限且交换 Tor 与滤过极限，得到所求同构，其第二参数由 $i=r,M=A$ 识别为 $H_J^r(A)$；$i>r$ 时有限 Koszul 复形已给消失。

**d)** 末端应为 $H^{i+1}_{I+J}(M)$。在 Noether 环上，用短正合列
$$
0\to A/(I^n\cap J^n)\xrightarrow{\ \mathrm{diag}\ }
A/I^n\oplus A/J^n\xrightarrow{\ (a,b)\mapsto a-b\ }A/(I^n+J^n)\to0.
$$
施行 $\operatorname{Ext}_A(-,M)$ 并取极限，给题示符号。$I^n+J^n$ 与 $(I+J)^n$ 共尾。$I^n\cap J^n$ 与 $(I\cap J)^n$ 的共尾性可证明如下：对每个 $k$ 到 $A/I^kJ^k$ 中工作，其内 $I^k\subseteq N=(0:J^k)$；Artin–Rees 给充分大 $n$ 时 $J^n\cap N\subseteq J^kN=0$，故在原环中 $I^n\cap J^n\subseteq I^kJ^k\subseteq (I\cap J)^k$。反向包含 $(I\cap J)^n\subseteq I^n\cap J^n$。

对任意环，d) 按字面可以失败。令 $A=\prod_{N\ge2}k[x,y]/(xy,x^N-y^N)$，$I=(x)$、$J=(y)$（变量逐坐标取值）。每个因子中的交由共同的非零元 $x^N=y^N$ 生成且平方为零，故 $(I\cap J)^2=0$。但是对每个 $n$，$I^n\cap J^n$ 包含第 $N$ 个坐标的单独元素 $z_N=x^N=y^N$，只要 $N\ge n$。取内射 $A$-模 $M=\operatorname{Hom}_k(A,k)$（由余诱导内射），及在所有 $z_N$ 上取 $1$ 的线性泛函。它属于 $\Gamma_{I\cap J}(M)=M$，却不属于 $\Gamma_I(M)+\Gamma_J(M)$，因为后者的每个元素杀掉某个 $I^n\cap J^n$。于是该点的正合性失败。

---

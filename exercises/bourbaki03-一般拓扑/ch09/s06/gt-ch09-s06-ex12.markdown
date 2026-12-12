## 题面

设 X 是可度量化空间，f 是 X 的紧子集的集 $\mathcal{R}(\mathbf{X})$ 到 $\overline{R}$ 中的映射，满足条件 $(\mathrm{CA}_{\mathrm{I}})$（对 X 的两个紧子集）与 $(\mathrm{CA}_{\mathrm{III}})$。对 X 的每个子集 A，用 $f_{*}(\mathrm{A})$ 表示对所有紧子集 K ⊂ A 的数 $f(\mathrm{K})$ 的上确界，用 $f^{*}(\mathrm{A})$ 表示对所有包含 A 的开集 U 的 $f_{*}(\mathrm{U})$ 的下确界。若 $f_{*}(\mathrm{A}) = f_{*}(\mathrm{A})$，则称 A 关于 f 是容许的。

a) 试证：对 X 的每个紧子集 L 与每个 $\varepsilon > 0$，存在开集 $U \supset L$，使对满足 $L \subset K \subset U$ 的 X 的每个紧子集 K，有 $f(K) \leqslant f(L) + \varepsilon$。（用反证法。）由此推出 X 的每个紧子集与每个开子集关于 f 都是容许的。

b) 假设 $f$ 满足下列条件：

(AL) 对 X 的每对紧子集 K, K'，有

$$
f (\mathbf {K} \cup \mathbf {K} ^ {\prime}) + f (\mathbf {K} \cap \mathbf {K} ^ {\prime}) \leqslant f (\mathbf {K}) + f (\mathbf {K} ^ {\prime}).
$$

试证：若 $(\mathbf{K}_i)$ 是具有下列性质的紧集的有限族：

$$
f \left(\bigcup_ {i} \mathrm{K} _ {i}\right) <   + \infty ,
$$

且 $(\mathbf{K}_i')$ 是以同一指标集为指标的另一紧集有限族，使 $\mathbf{K}_i' \subset \mathbf{K}_i$ 且 $f(\mathbf{K}_i') > -\infty$（对每个 $i$），则

$$
f \left(\bigcup_ {i} \mathrm{K} _ {i}\right) - f \left(\bigcup_ {i} \mathrm{K} _ {i} ^ {\prime}\right) \leqslant \sum_ {i} \left(f \left(\mathrm{K} _ {i}\right) - f \left(\mathrm{K} _ {i} ^ {\prime}\right)\right).
$$

设 $(\mathbf{A}_i), (\mathbf{B}_i)$ 是 $\mathbf{X}$ 的子集的两个有限族，具有同一指标集，使 $\mathbf{B}_i \subset \mathbf{A}_i$（对每个 $i$），$f^* \left( \bigcup_i \mathbf{A}_i \right) < +\infty$ 且 $f^*(\mathbf{B}_i) > -\infty$（对每个 $i$）。试证：若 $f$ 满足 (AL)，则

$$
f ^ {*} \left(\bigcup_ {i} \mathrm{A} _ {i}\right) - f ^ {*} \left(\bigcup_ {i} \mathrm{B} _ {i}\right) \leqslant \sum_ {i} \left(f ^ {*} (\mathrm{A} _ {i}) - f ^ {*} (\mathrm{B} _ {i})\right).
$$

[化归到指标集含两个元素的情形。先考虑 $A_{i}$ 与 $B_{i}$ 都是开集的情形，并利用下面的引理：若 $U_{1}, U_{2}$ 是两个开集，K 是包含于 $U_{1} \cup U_{2}$ 中的紧集，则存在紧集 $K_{i} \subset U_{i}$（i = 1, 2），使 $K \subset K_{1} \cup K_{2}$。] c) 假设 f 满足条件 (AL)。试证：对 X 的子集的每个递增序列 $(\mathbf{A}_{n})$（满足 $f^{*}(\mathbf{A}_{n}) > -\infty$），有 $f^{*}\left(\bigcup_{n} \mathbf{A}_{n}\right) = \sup_{n} f^{*}(\mathbf{A}_{n})$[利用 b)]。由此推出：若 f 不取值 $-\infty$（在 $\Re(\mathbf{X})$ 上），则 $f^{*}$ 是 X 上的一个容度。

d) 假设 $f$ 满足条件 (AL)。试证：任意容许集序列 $(\mathbf{A}_n)$（使 $f^*(\mathbf{A}_n) > -\infty$，对每个 $n$）之并是容许的。[利用 b) 与 c)。]

## 解答

题面的“容许”应读为 $f_*(A)=f^*(A)$。由单调性，总有 $f_*(A)\le f^*(A)$，并且开集 $U$ 直接满足 $f^*(U)=f_*(U)$。

**a)** 以下较一般的表述在允许无穷值时也成立：若实数 $a>f(L)$，存在开邻域 $U$，使 $L\subset K\subset U$ 的每个紧集 $K$ 满足 $f(K)\le a$。对 $L=\varnothing$ 可取 $U=\varnothing$。若结论失败，固定相容度量，从每个 $\{d(\cdot,L)<1/n\}$ 内选紧集 $K_n\supset L$ 使 $f(K_n)>a$。令 $M_n=L\cup\bigcup_{k\ge n}K_k$。它紧：任何覆盖 $L$ 的有限组开集的并包含其某个正半径邻域，故也含足够靠后的全部 $K_k$，剩下有限个紧集可再有限覆盖。$M_n$ 递减且交为 $L$。由 $(\mathrm{CA}_{\mathrm{III}})$，$f(L)=\inf_n f(M_n)\ge a$，矛盾。对于 $K\subset U$ 不一定含 $L$，将其换成 $K\cup L$ 便也有 $f(K)\le a$，故 $f^*(L)=f(L)=f_*(L)$。$f(L)=+\infty$ 时等式直接由单调性得到。若 $f(L)$ 有限，取 $a=f(L)+\varepsilon$ 得题式。若 $f(L)=-\infty$，题式本身未必成立：在 $[0,1]$ 上令 $f(K)=\log(\max K)$，约定空集最大值为零、$\log0=-\infty$。最大值保持紧集递减交（若某项为空则随后皆空），故有两容量条件，但 $L=\{0\}$ 的每个邻域内都有含 $L$ 而 $f$ 值有限的紧集。上面用任意实阈值 $a$ 的证明仍给出容许性。

**b)** 对紧集 $A\subset B$ 及共同紧集 $C$，在所需值均有限时，用 (AL) 于 $B,A\cup C$，再用 $A\subset B\cap(A\cup C)$，得
\[
f(B\cup C)-f(A\cup C)\le f(B)-f(A).
\]
依次把 $K_i'$ 替换为 $K_i$ 并相加，因题设限制所有出现的值须有限，即得第一式。

先对开集 $B_i\subset A_i$ 证第二式。任一紧集 $K\subset\bigcup_i A_i$ 可用有限个相对开小邻域覆盖，各邻域的相对闭包包含于某 $A_i$（在紧度量子空间 $K$ 中缩小）。按指标合并其闭包得到紧集 $P_i\subset A_i$，覆盖 $K$。对给定 $\epsilon>0$，再取紧集 $L_i\subset B_i$ 使 $f(L_i)>f_*(B_i)-\epsilon$。应用第一式于 $K_i=P_i\cup L_i$、$K_i'=L_i$，用单调性估计左边，得到
\[
f(K)-f_*\!\left(\bigcup_i B_i\right)\le
\sum_i\bigl(f_*(A_i)-f_*(B_i)+\epsilon\bigr).
\]
对 $K$ 取上确界，令 $\epsilon\downarrow0$，并用开集的 $f^*=f_*$，即得开集情形。

一般 $A_i,B_i$，先选开 $O$ 包含 $\bigcup_i A_i$ 且 $f_*(O)<+\infty$。在其中选开 $U_i\supset A_i$ 使 $f_*(U_i)\le f^*(A_i)+\epsilon$。再选开 $V\supset\bigcup_iB_i$ 使 $f_*(V)\le f^*(\bigcup_iB_i)+\epsilon$，置 $V_i=V\cap U_i$。这些值都满足所需有限性，且 $f_*(V_i)\ge f^*(B_i)$。对 $V_i\subset U_i$ 用已经证明的不等式，左边从下界估计为 $f^*(\bigcup_i A_i)-f^*(\bigcup_i B_i)-\epsilon$，右边每项至多 $f^*(A_i)-f^*(B_i)+\epsilon$。令 $\epsilon\downarrow0$ 得结论。

**c)** 可先假设 $f$ 有有限上界。一般情形对每个实数 $M$ 用截断 $f_M=\min(f,M)$，因为上、下确界与该截断交换，所以其内外扩张分别是 $f_*,f^*$ 的同一截断。$f_M$ 保持 (AL)：若一侧输入值已 $\ge M$，用 $f_M(K\cup K')\le M$ 和交集值不超过另一输入；若两输入值低于 $M$ 且交集值有限，由原不等式及降低并集值即可，交集值 $-\infty$ 时截断后的不等式直接成立。它也保持两容量条件。

设 $A_n$ 递增，给定 $\epsilon>0$，选开 $U_n\supset A_n$ 使 $f_*(U_n)\le f^*(A_n)+2^{-n}\epsilon$。用 b) 于前 $m$ 个 $U_i$ 与 $A_i$，因 $\bigcup_{i\le m}A_i=A_m$，得
\[
f_*\!\left(\bigcup_{i\le m}U_i\right)\le f^*(A_m)+\epsilon.
\]
每个包含于 $\bigcup_iU_i$ 的紧集都被有限个 $U_i$ 覆盖，故左边的上确界是 $f_*(\bigcup_iU_i)$。由外扩张定义，$f^*(\bigcup_iA_i)\le\sup_i f^*(A_i)+\epsilon$。反向不等式由单调性，故 c) 成立。取消上界时让 $M\to+\infty$。若 $f$ 不取 $-\infty$，所有 $f^*(A_i)\ge f(\varnothing)>-\infty$，所以得到 $(\mathrm{CA}_{\mathrm{II}})$；其余两条由单调性与 a) 的紧集等式得到。因此 $f^*$ 是容量。

**d)** 先证有限并。截断 $f_M$ 仍使各 $A_i$ 容许，故可取紧集 $K_i\subset A_i$，使 $f_M(K_i)>f_M^*(A_i)-\epsilon$。由 b)，
\[
f_M^*\!\left(\bigcup_iA_i\right)
\le f_M\!\left(\bigcup_iK_i\right)+m\epsilon
\le (f_M)_*\!\left(\bigcup_iA_i\right)+m\epsilon.
\]
令 $\epsilon\downarrow0$，再令 $M\to+\infty$，得有限并容许。令 $B_n=\bigcup_{i\le n}A_i$，则由 c)，$f^*(\bigcup_i A_i)=\sup_n f^*(B_n)=\sup_n f_*(B_n)\le f_*(\bigcup_i A_i)$。反向不等式总成立，故可数并容许。

---

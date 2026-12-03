## 题面

设 C 是一个 A-复形，M 是一个 A-模。称 M 被 C 的扩张（相应地，C 被 M 的扩张）的模为分次 k-模

$$
\mathcal {E} x t _ {\mathrm{A}} (\mathrm{C}, \mathrm{M}) = \mathrm{H} (\operatorname{Homgr} _ {\mathrm{A}} (\mathrm{C}, \mathrm{I} (\mathrm{M}))) \quad \left(\text { resp. } \mathcal {E} x t _ {\mathrm{A}} (\mathrm{M}, \mathrm{C}) = \mathrm{H} (\operatorname{Homgr} _ {\mathrm{A}} (\mathrm{L} (\mathrm{M}), \mathrm{C}))\right).
$$

若 $f: \mathbf{C} \to \mathbf{C}'$ 是一个复形态射且 $g: \mathbf{M} \to \mathbf{M}'$ 一个A-模的同态，我们设 $\mathcal{E}xt_{\mathbf{A}}(f, g) = \mathrm{H}(\mathrm{Homgr}(f, \mathrm{l}(g)))$ , $\mathcal{E}xt_{\mathbf{A}}(g, f) = \mathrm{H}(\mathrm{Homgr}(\mathrm{L}(g), f))$ .

a) 若 $f: \mathbf{C} \to \mathbf{C}'$ 是一个拟同构，则 $k$ -同态 $\mathcal{E}xt_{\mathbf{A}}(f, 1)$ 与 $\mathcal{E}xt_{\mathbf{A}}(1, f)$ 都是双射的。若C是投射的且在右侧有界（相应地，内射的且在左侧有界），则 $k$ -分次模 $\mathcal{E}xt_{\mathbf{A}}(\mathbf{C}, \mathbf{M})$ (相应地， $\mathcal{E}xt_{\mathbf{A}}(\mathbf{M}, \mathbf{C})$ )同构于 $\mathrm{H}(\mathrm{Homgr}_{\mathbf{A}}(\mathbf{C}, \mathbf{M}))$ (相应地， $\mathrm{H}(\mathrm{Homgr}_{\mathbf{A}}(\mathbf{M}, \mathbf{C}))$) 。

b) 设 $0 \to C' \to C \to C'' \to 0$ 是A-复形的一个正合序列，且 $0 \to M' \to M \to M'' \to 0$ 是A-模的一个正合序列。证明存在正合序列

$$
\begin{array}{l} \dots \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{C} ^ {\prime \prime}, \mathrm{M}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{C}, \mathrm{M}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{C} ^ {\prime}, \mathrm{M}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n + 1} (\mathrm{C} ^ {\prime \prime}, \mathrm{M}) \to \dots \\ \dots \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{C}, \mathrm{M} ^ {\prime}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{C}, \mathrm{M}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{C}, \mathrm{M} ^ {\prime \prime}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n + 1} (\mathrm{C}, \mathrm{M} ^ {\prime}) \to \dots \\ \dots \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{M}, \mathrm{C} ^ {\prime}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{M}, \mathrm{C}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{M}, \mathrm{C} ^ {\prime \prime}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n + 1} (\mathrm{M}, \mathrm{C} ^ {\prime}) \to \dots \\ \dots \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{M} ^ {\prime \prime}, \mathrm{C}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{M}, \mathrm{C}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n} (\mathrm{M} ^ {\prime}, \mathrm{C}) \to \mathcal {E} x t _ {\mathrm{A}} ^ {n + 1} (\mathrm{M} ^ {\prime \prime}, \mathrm{C}) \to \dots \end{array}
$$

c) 证明存在一个谱序列 ``E（X，第 175–177 页，习题 14 至 17）收敛到 $\mathcal{E}xt_{\mathrm{A}}(\mathrm{C},\mathrm{M})$ 使得 $E_2^{pq} = H^q (\mathrm{Ext}_A^p (\mathrm{C},\mathrm{M}))$ 若 C 上有界，证明存在一个谱序列 'E，收敛到 $\mathcal{E}xt_{\mathrm{A}}(\mathrm{C},\mathrm{M})$ ，使得 $E_2^{pq} = \mathrm{Ext}_A^p (\mathrm{H}_q(\mathrm{C}),\mathrm{M})$ （考虑双复形 $\mathrm{Homgr}_{\mathrm{A}}(\mathrm{C},\mathrm{I}(\mathrm{M}))$ ）。

## 解答

**(a)** 下有界投射复形到无同调复形的任意链映射均无伦。确切地说，从最低次递推，待消去的分量落在循环中，再利用投射性从前一微分的满射提升。在无同调复形到上有界内射复形的方向，取对偶论证，从最高次递推，用内射性由边界子模延拓。对两个构造应用任意移位，得到 $\operatorname{Homgr}(L(M),D)$ 和 $\operatorname{Homgr}(D,I(M))$ 在 $D$ 无同调时也无同调。由拟同构的锥无同调，得到题设的两个双射。若 $C$ 下有界且逐项投射，则对 $M\to I(M)$ 的锥也可用第一条结论，故 $\operatorname{Homgr}(C,M)\to\operatorname{Homgr}(C,I(M))$ 是拟同构。若 $C$ 上有界且逐项内射，对 $L(M)\to M$ 的锥用第二条，得 $\operatorname{Homgr}(M,C)\to\operatorname{Homgr}(L(M),C)$ 是拟同构。

**(b)** 对复形的短正合列，$\operatorname{Homgr}(-,I(M))$ 及 $\operatorname{Homgr}(L(M),-)$ 逐次取 Hom 及积后仍短正合，原因分别是内射性和投射性。得到第一、第三列。对模的短正合列，取逐次分裂的内射余分解与投射分解的短正合列，这是余分解和分解的马蹄引理。分别应用 $\operatorname{Homgr}(C,-)$ 和 $\operatorname{Homgr}(-,C)$，得到第二、第四列。分解的比较映射同伦唯一，故长列中的映射与题设一致。

**(c)** 双复形是 $\operatorname{Hom}_A(C_q,I^p(M))$，全次数为 $p+q$。先对 $p$ 取上同调并再对 $q$ 取上同调，第二页为 $H^q(\operatorname{Ext}_A^p(C,M))$。先对 $q$ 取上同调时，$I^p(M)$ 的内射性给出 $\operatorname{Hom}_A(H_q(C),I^p(M))$，再对 $p$ 取上同调给出 $\operatorname{Ext}_A^p(H_q(C),M)$。若 $C$ 下有界，各全次数只涉及有限个分量，故两者都收敛；法文题第二处的 *borné à droite* 在本章同调编号下就是下有界。

不过对任意 $C$ 的收敛断言按题引第 14 题的定义不成立，且中文此处的「上有界」也不能保证该收敛。设 $k$ 为有限域，$A=k[\varepsilon]/(\varepsilon^2)$，$M=k$，取 $C_q=k$（$q\le0$），微分全为零。$\operatorname{Ext}_A^p(k,k)=k$ 对所有 $p\ge0$ 成立，可用乘以 $\varepsilon$ 的自由分解计算。两个谱序列的第二页在每条总次数的对角线上均有无穷个 $k$，且双复形分解成独立的 $q$ 列，无高阶微分。另一方面，Hom 全复形用积，故其固定次数的上同调是可数无穷多个 $k$ 的积。若题引意义下收敛，其穷尽且最终为零的整数过滤每一商至多一维，于是该上同调至多可数维。这与上述积在有限域上不可数矛盾。

---

## 题面

设 σ 是环 A 的一个自同构。

a) 我们用 $\mathbf{A}_{\sigma}[\mathbf{X}]$ 表示在 VIII，§ 1，第 3 号中定义的环。证明

$$
\mathrm{dh} (\mathbf {A} _ {\sigma} [ \mathbf {X} ]) = \mathrm{dh} (\mathbf {A}) + 1.
$$

（不等式 dh(A $_{\sigma}$ [X]) $\geqslant$ dh(A) + 1 由习题 14， $b$ ) 得出；对于相反的不等式，可借鉴 X，第 142 页，引理 3， $a$ 的证明。）

b) 我们用 $\mathbf{A}_{\sigma}[[\mathbf{X}]]$ 表示在 IV，§ 4，习题 8 中定义的环。证明：若 A 是诺特环，则我们有 $\mathrm{dh}(\mathbf{A}_{\sigma}[[\mathbf{X}]))=\mathrm{dh}(\mathbf{A})+1$ （利用习题 14）。

## 解答

**a)** 置 $R=A_\sigma[X]$，采用 $Xa=\sigma(a)X$。对左 $R$-模 $M$，令 $M'$ 是把其 $A$-作用扭为 $a\cdot m=\sigma^{-1}(a)m$ 所得的模。有短正合列
$$
0\longrightarrow R\otimes_A M'
\xrightarrow{d}R\otimes_A M
\xrightarrow{r\otimes m\mapsto rm}M\longrightarrow0,\qquad
d(r\otimes m)=rX\otimes m-r\otimes Xm.
$$
由 $aX=X\sigma^{-1}(a)$ 验证 $d$ 平衡。按右 $A$-基 $X^i$ 比较最高次得 $d$ 单射；在余核中可将 $X^i\otimes m$ 逐次降为 $1\otimes X^im$，得所示余核。因 $R$ 自由右 $A$，诱导函子保存正合与投射性。若 $\operatorname{dh}(A)$ 有限，两诱导项投射维数至多此值，故得到上界。

对下界，令 $A$-模 $M,N$ 都经 $X\mapsto0$ 成为 $R$-模。取 $M$ 的投射 $A$-分解 $P_\bullet$，上述 $d$ 此时只有第一项，提升为正合诱导分解间的链映射 $r\otimes p\mapsto rX\otimes p$。其映射锥是 $M$ 的投射 $R$-分解。应用 $\operatorname{Hom}_R(-,N)$ 时，跨两列的微分为零，因为 $XN=0$。故 $\operatorname{Ext}_A^j(M',N)$ 是 $\operatorname{Ext}_R^{j+1}(M,N)$ 的直和项。扭曲是自等价，故可取非零的 $\operatorname{Ext}_A^j(M',N)$ 到达 $\operatorname{dh}(A)$，若该维数无穷则可取任意高次数，得到下界。

**b)** 置 $R=A_\sigma[[X]]$。它是左诺特的：对一左理想，按首项次数收集首项系数（将第 $i$ 次系数用 $\sigma^{-i}$ 扭回），得到逐次递增的左理想列，故最终稳定。对稳定前的各级及稳定级，各选有限个生成首项，取原理想中的相应幂级数。逐次消去任一元素的首项，得到这些固定级数的线性组合；各系数在 $X$-进意义收敛，等式逐项成立。若采用右系数 $X^i a_i$，这些首项理想直接由右置系数 $a_i$ 定义。另 $X\in\operatorname{rad}R$，因为 $1-rX$ 由几何级数可逆。给定循环左 $R$-模，取 $0\to L\to R\to M\to0$。$X$ 在 $L$ 上单射，由习题 14(c) 有 $\operatorname{dp}_R L=\operatorname{dp}_A(L/XL)\le\operatorname{dh}(A)$。由习题 6 得上界。

仍用 a) 的映射锥证明下界，这次按习题 6 取 $M'$ 为循环 $A$-模，便可取各项有限生成自由的 $A$-分解，并扭曲得到 $M$ 的分解。$R_A$ 是各右系数的积；对有限秩自由模，张量 $R$ 就是逐系数取积，因此此分解诱导到 $R$ 后仍正合。对 $X$ 作用零的 $M$ 和 $M'$，右移算子 $r\otimes m\mapsto rX\otimes m$ 在逐系数表示中单射，像是常数项为零的部分；这里 $M,M'$ 有限表示，因而其张量也可从有限表示逐系数计算。于是映射锥仍是所需分解，同样得到 Ext 的直和项及下界。

---

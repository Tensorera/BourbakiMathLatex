## 题面

**第 10 题** ¶

设 A 为一个环，其中每个理想都是素理想之积。

**(a)** 证明对 A 的每个素理想 p，A/p 是 Dedekind 整环（习题 9）。

**(b)** 证明 A 的极小素理想  的集$\mathfrak{p}_i$$\mathbf{A}$证明 A 的极小素理想  的集合是有限的（将 (0) 分解为素理想之积）。

**(c)** 假设 $\mathbf{A} / \mathfrak{p}_i$ 不是域。证明若 $y \in \mathfrak{p}_i$，则对所有 $x \in \mathbf{A} - \mathfrak{p}_i$，存在 $z \in \mathfrak{p}_i$，使 $y = zx$。（在 A 中考虑 Ax 和 Ax + Ay 分解为素理想之积，并考虑它们在 $\mathbf{A} / \mathfrak{p}_i$ 中的相应分解。）推出对所有非零 $y \in \mathfrak{p}_i$，$Ay = \mathfrak{p}_i$（考虑 $\mathfrak{p}_i / Ay$，将 Ay 分解为素理想之积）；最后证明 $\mathfrak{p}_i = \mathfrak{p}_i^2$，从而在 $\mathfrak{p}_i$ 中存在幂等元 $e_i$，使 $\mathfrak{p}_i = Ae_i$（参见第二章 § 4 习题 15）。于是 A 是环 $Ae_i$ 与环 $\mathbf{A}(1 - e_i)$ 的直积，后者同构于 Dedekind 整环 $\mathbf{A} / \mathfrak{p}_i$。

**(d)** 现在假设所有 $p_{i}$ 都是极大理想，于是 A 是形如 $A/p_{i}^{v_{i}}$ 的环的直积（第二章 § 1 第 2 节命题 5），因此只需考察 A 为准素环或 A 的唯一素理想 p 为幂零的情形。证明在此情形下，该假设蕴含 A 是主理想环（代数第七章 § 1 习题 5、6）。

**(e)** 由 (c) 和 (d) 推出 A 是有限个 Dedekind 整环与一个主理想环的乘积。

## 解答

**(a)** 该分解性质传给任意商：将原环中的理想和它的素因子收缩到商时，所分解的理想包含商核，因而各因子也包含商核。故 $A/\mathfrak p$ 仍满足性质，应用习题 9 (c)。

**(b)** 写 $(0)$ 为有限个素理想的积。每个极小素理想包含至少一个因子，且因极小性等于该因子，故极小素理想有限。由 (a) 还知每个非极大的素理想都是极小的，否则在其下方某素理想的 Dedekind 整环商中会有非零非极大素理想。

**(c)** 题列的两个中间断言在一般环中不成立。例如 $A=k[T]\times k[U]$ 的每个理想均为素理想之积，取 $\mathfrak p=0\times k[U]$，则 $A/\mathfrak p=k[T]$ 不是域。取 $x=(1,0)\notin\mathfrak p$、$y=(0,1)\in\mathfrak p$，不能有 $y=zx$。另取 $y=(0,U)\ne0$，也有 $Ay\ne\mathfrak p$。下面证明预期的幂等元分裂。

先局部化到任一极大理想 $\mathfrak m$；分解性质保持，记局部环为 $R$。若 $\mathfrak mR$ 不极小，由于极小素理想有限并全都不同于它，可用素理想回避取 $x\in\mathfrak mR$ 且不属于任何极小素理想。对 $(x)$ 的分解，任一因子含 $x$，所以不是极小素理想，只能是 $\mathfrak mR$。故 $(x)=(\mathfrak mR)^h$ 对某个 $h\ge1$ 成立。

再看 $\mathfrak mR/(\mathfrak mR)^2$。若它有严格的非零真子空间，对应的中间理想根为 $\mathfrak mR$，所以在分解中每个因子只能是 $\mathfrak mR$，与其严格处于一次与二次幂之间矛盾。故该空间维数至多一。选一个元 $a$ 生成它（零维可取 $a=0$），有 $\mathfrak mR=(a)+(\mathfrak mR)^2$。模 $(a)$ 后，极大理想等于其平方，因而等于其 $h$ 次幂，故 $\mathfrak mR=(a,x)$ 有限生成。Nakayama 引理进一步给出 $\mathfrak mR=(a)$。

任一非极大极小素理想 $P$ 都满足 $a\notin P$ 而 $P\subset aR$，故由素性 $P=aP=(\mathfrak mR)P$。若有 $0\ne y\in P$，对 $(y)$ 分解时至少有一个素因子包含于 $P$，故等于 $P$。于是 $(\mathfrak mR)(y)=(y)$，与 Nakayama 引理矛盾。因此 $P=0$，$R$ 是整环，只有一个极小素理想。特别地，对原环任一非极大极小素理想 $\mathfrak p_i$，每个包含它的极大理想处都有 $\mathfrak p_i A_{\mathfrak m}=0$。

现在任意两个极小素理想都互素：若同在某极大理想下，一者不可能已极大，而上述局部化将产生两个互异极小素理想，矛盾。固定一个零理想的分解，令 $e_i'>0$ 是极小素理想 $\mathfrak p_i$ 在其中出现的次数。局部化到包含 $\mathfrak p_i$ 的极大理想，若 $\mathfrak p_i$ 非极大，它已局部化为零；若它极大，则唯一可能留在该局部化中的素因子就是它，所以 $(\mathfrak p_i A_{\mathfrak p_i})^{e_i'}=0$。由逐极大局部检验，$\prod_i\mathfrak p_i^{e_i'}=0$，且对非极大 $\mathfrak p_i$ 有 $\mathfrak p_i^{e_i'}=\mathfrak p_i$（在其上方局部化均为零，其余处均为单位理想）。中国剩余定理遂给
$$
A\simeq\prod_i A/\mathfrak p_i^{e_i'}.
$$
若 $\mathfrak p_i$ 非极大，相应因子为 $A/\mathfrak p_i$。取在这个因子为零、在其余因子为 $1$ 的幂等元 $e_i$，则 $\mathfrak p_i=Ae_i$，得到所求分裂。

**(d)** 所有极小素理想都极大时，上式的各因子为只有一个素理想 $P$ 且 $P$ 幂零的环。分解性质意味着每个真理想都是 $P$ 的幂。若 $P\ne0$，则由无严格中间理想，$P/P^2$ 至多一维；因 $P$ 幂零，不可能有 $P=P^2\ne0$。选生成元 $a$ 模 $P^2$，反复用 $P=(a)+P^2$ 直到幂零阶，得 $P=(a)$。所以所有理想皆为主；$P=0$ 时因子为域，也成立。有限直积仍为主理想环。

**(e)** 将 (c) 的分裂与 (d) 合用，非极大极小素理想给出有限个 Dedekind 整环因子，其余有限个主理想环因子合成一个主理想环。

---

## 题面

¶ 若 E 的每个元素 x 都是左可消去的，则称 E 为左半群。(a) 若 u 是幂等元（§ 1，第 4 号），则对所有 $x \in E$ 有 ux = x（利用习题9(a)）；u 是 Eu 上诱导的律的单位元。

(b) 若 $u$ 与 $v$ 是 $\mathbf{E}$ 的两个不同的幂等元，则 $\mathrm{Eu} \cap \mathrm{Ev} = \varnothing$ ，且集合 $\mathrm{Eu}$ 与 $\mathrm{Ev}$ （配备由 $\mathbf{E}$ 上的律诱导的律）是同构的。

(c) 设 R 为诸集合 Eu（u 遍历 E 的幂等元集合）的并集的补集。证明 ER ⊂ R；由此 R 是 E 的稳定子集。若 R 非空，则 $aR \neq R$ 对所有 $a \in R$ 成立（利用习题 9(a) 证明：否则 R 将包含一个幂等元）；特别地，此时 R 是无限的。R 称为左半群 E 的剩余。

(d) 若 R 非空且 E 中至少存在一个幂等元 u（即 $E \neq R$ ），则对所有 $x \in REu$ , $xEu \neq Eu$ ；特别地，REu 中没有元素在 Eu 中可逆，且 REu 是无限集（利用习题 8）。

(e) 若 E 有单位元 e，则 e 是 E 中唯一的幂等元且 R 为空（注意 E = Ee）。

(f) 若 E 中存在一个右可消去的元素 $a$ （特别地，若 E 上给定的律是交换的），则要么 E 有单位元，要么 $\mathbf{E} = \mathbf{R}$ （注意，若存在幂等元 $u$ ，则 $xa = xua$ 对所有 $x \in \mathbf{E}$ 成立）。例如，若 E 是整数 $\geqslant 1$ 的集合并赋予加法，则 E 是一个交换半群且 $\mathbf{E} = \mathbf{R}$ 。

(g) 若存在 $a \in \mathbf{E}$ 使得 $\delta_a$ 是满射的，则要么 $\mathbf{E}$ 有单位元，要么 $\mathbf{E} = \mathbf{R}$ （分别考察 $a \in \mathbf{R}$ 的情形与 $a \in \mathbf{Eu}$ （对某个幂等元 $u$ ）的情形）。

## 解答

**(a)** 由 $u^2=u$ 和习题 9(a) 得 $ux=x$ 对一切 $x\in E$ 成立。$Eu$ 恰为满足 $xu=x$ 的元素集合。若 $x,y$ 都满足此条件，则 $(xy)u=x(yu)=xy$，所以 $Eu$ 稳定，而 $u$ 是其中的两侧单位元。

**(b)** 若 $x\in Eu\cap Ev$，则 $xu=x=xv$，左消去 $x$ 得 $u=v$。映射 $Eu\to Ev$，$x\mapsto xv$，的逆为 $y\mapsto yu$，因为 $vu=u$、$uv=v$。它保持乘法，因为 $(xv)(yv)=x(vy)v=(xy)v$。

**(c)** 若 $r\in R$ 而 $ar\in Eu$，则 $a(ru)=ar$，消去 $a$ 得 $ru=r$，即 $r\in Eu$，矛盾。故 $ER\subseteq R$，所以 $RR\subseteq R$。若某个 $a\in R$ 满足 $aR=R$，可取 $u\in R$ 使 $au=a$。由习题 9(a) 得 $ux=x$，特别是 $u^2=u$，与 $u\in R$ 矛盾。若 $R$ 有限且非空，则其上的任一左平移都是单射，因而又是满射，矛盾。

**(d)** 写 $x=rm$，其中 $r\in R$、$m\in Eu$。若 $xEu=Eu$，可取 $y\in Eu$ 使 $rmy=u$。令 $t=my$、$v=tr$，则 $v^2=t(rt)r=tur=tr=v$，且 $rv=(rt)r=ur=r$。于是 $r\in Ev$，矛盾。因此 $xEu\ne Eu$，而在 $Eu$ 中可逆的元素的左平移必满射。

$REu$ 非空且稳定，因 $(rm)(r'm')=((rm)r')m'$，其中 $(rm)r'\in R$。若 $REu$ 有限，任取其中一元，其正幂由习题 8 产生幂等元。该幂等元同时属于 $Eu$，故由左消去和 $Eu$ 中的单位元 $u$ 必等于 $u$。但 $u$ 可逆，矛盾。

**(e)** 若 $e$ 是单位元且 $u^2=u$，由 (a) 有 $ue=e$，而 $ue=u$，故 $u=e$。又 $E=Ee$，所以 $R=\varnothing$。

**(f)** 若不存在幂等元，则 $E=R$。若存在幂等元 $u$，取题设给出的右可消去元 $a$。由 $ua=a$ 得 $(xu)a=xa$，右消去 $a$ 得 $xu=x$。结合 (a) 可知 $u$ 是单位元。正整数加法处处可消去，且没有幂等元，所以在该例中 $E=R$。

**(g)** 若 $a\in R$，因 $ER\subseteq R$ 且 $Ea=E$，得 $E=R$。若 $a\in Eu$，任取 $x\in E$，利用满射性写成 $x=ya$，则 $xu=y(au)=ya=x$。结合 (a) 可知 $u$ 是单位元。

---

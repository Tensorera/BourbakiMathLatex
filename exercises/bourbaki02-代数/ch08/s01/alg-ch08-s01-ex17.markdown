## 题面

设 E 是一个幺半群，e 是其单位元，S 是 E 的一个子集，$S'$ 是 E 的由 S 生成的子幺半群。我们说 S 在 E 上容许左分式演算，如果下列两个（当 E 交换时是重言式的）条件被满足：

(i) 对每个 $a \in \mathrm{E}$ 与每个 $s \in \mathrm{S}$ ，存在 $b \in \mathrm{E}$ 与 $t \in \mathrm{S}'$ ，使得 $ta = bs$ 。

(ii) 对每组的 $a \in \mathrm{E}$ 、 $b \in \mathrm{E}$ 与 $s \in \mathrm{S}$ ，若 $as = bs$ ，则存在 $t \in \mathrm{S}'$ ，使得 $ta = tb$ 。

$a)$ 假设存在一个同态 $u$ ，它从 E 映到幺半群 $\mathrm{E}'$ ，使得 $u(\mathrm{S})$ 的每个元素在 $\mathrm{E}'$ 中可逆，且对 E 中的每对 $a, b$ ，若 $u(a) = u(b)$ ，则存在 $s \in \mathrm{S}'$ ，使得 $sa = sb$ 。则 S 在 E 上容许左分式演算。

b) 假设 S 在 E 上容许左分式演算。在 $E \times S'$ 中，我们用 $(a, s) \sim (b, t)$ 表示关系``存在 E 中的 c 与 d，使得 ca = db 且 $cs = dt \in S'$ 。''这是一个等价关系。我们令 $S^{-1}E = (E \times S') / \sim$ ，并用 $\varepsilon : E \to S^{-1}E$ 表示把 $a \in E$ 映到 $(a, e)$ 的类的映射。在 $S^{-1}E$ 上存在唯一的幺半群结构，使得 $\varepsilon$ 是保单位元的同态，使得 $\varepsilon(s)$ 对每个 $s \in S$ 可逆，且使得对 $(a, s) \in E \times S'$ ，$(a, s)$ 在 $S^{-1}E$ 中的类等于 $\varepsilon(s)^{-1}\varepsilon(a)$ 。我们说 $S^{-1}E$ 是 E 的相伴于 S 的左分式幺半群。当幺半群 E 交换时，它与 I, §2, No. 4, p. 18 中定义的那个一致。

c) 设 $a, b$ 在 E 中。$\varepsilon(a) = \varepsilon(b)$ 成立，当且仅当存在 $s \in S'$ ，使得 $sa = sb$ 。映射 $\varepsilon$ 是单射的（相应地，双射的），当且仅当 S 的每个元素是右正则的（相应地，可逆的）。

d) 设 f 是从 E 到幺半群 F 的一个保单位元同态，使得 $f(\mathrm{S})$ 的每个元素在 F 中可逆。存在唯一的同态 $\overline{f}: S^{-1}E \to F$ ，使得 $f = \overline{f} \circ s$ 。若 f 是单射，则 $\overline{f}$ 是单射。

e) 我们说 S 在 E 上容许右分式演算，如果它在 E 的反幺半群 $E^{o}$ 上容许左分式演算。在这种情形，定义 E 的相伴于 S 的右分式幺半群 $ES^{-1}$ ，注意到 $(\mathrm{ES}^{-1})^{\circ} = \mathrm{S}^{-1}(\mathrm{E}^{\circ})$ ，并对右分式幺半群改写 b)。若 S 在 E 上容许左、右分式演算，则幺半群 $S^{-1}E$ 与 $ES^{-1}$ 典范同构。

## 解答

记 $D=S'$。分别对分母 $s$ 的乘积长度归纳，可将条件 (i)、(ii) 中的 $s\in S$ 换为 $s\in D$。例如把 $s=s_1s_2$ 时的 $a s=b s$ 看作关于最右因子 $s_2$ 的等式，先取一个左乘子消去它，再消去 $s_1$。对 (i) 用 $t_2a=b_2s_2$、$t_1b_2=b_1s_1$ 即有 $t_1t_2a=b_1s_1s_2$。

**a)** 按题面，结论不成立。令 $E$ 为字母 $a,s$ 的自由幺半群，$E'$ 为对应的自由群，$u$ 为单射，$S=\{s\}$。题给条件均满足，但 $s^na$ 不可能以 $s$ 结尾，所以 (i) 失败。自然的补充条件是 $u(a)u(s)^{-1}$ 总能写作 $u(t)^{-1}u(b)$，$t\in D$。此时有 $u(ta)=u(bs)$，按题设存在 $q\in D$ 使 $qta=qbs$，得到 (i)。而 $as=bs$ 时直接在 $E'$ 中消去 $u(s)$，再按题设清除左乘子，即得 (ii)。

**b)** 任意 $s,t\in D$ 都有落在 $D$ 的共同左倍数 $cs=dt$，由 (i) 得到。若 $cs=dt=w\in D$ 与 $c's=d't=w'\in D$ 是两种选择，取 $pw=qw'\in D$，则 $pc s=qc's$、$pd t=qd't$。连续用 (ii) 找一个 $k\in D$ 同时使 $kpc=kqc'$、$kpd=kqd'$。故两种共同倍数可进一步合并，连同其乘子一并相等。此论证同样适用于两个等式只共享一个分母，只需清除该分母。由此，题中的 $\sim$ 是等价关系：传递时合并两个等式共有的中间分母，再反映到两边的分子；自反和对称显然。等价的两对恰可通过操作 $(a,s)\mapsto(ca,cs)$（$cs\in D$）扩张成同一对。

记类为 $[a,s]$。取 $u\in D,v\in E$ 使 $ua=vt$，定义
$$
[a,s][b,t]=[vb,us].
$$
若另选 $u',v'$，取 $pu=qu'\in D$；从 $pv t=qv't$ 用 (ii) 左乘清除 $t$，两结果便有公共扩张。若先把第一对扩大为 $(ca,cs)$，新选择满足 $u'ca=v't$。取 $p u s=q u'c s\in D$，清除 $s$ 后有 $kpu=kqu'c$，由此 $kpv t=kqv't$，再清除 $t$ 便得到两结果的公共扩张。若先扩大第二对为 $(cb,ct)$，新选择满足 $u'a=v'ct$；取 $p u s=q u' s$，同样消去 $s$ 后再消去 $t$，得到 $kpv=kqv'c$（把两次左乘子合并记作 $k$），分子和分母均一致。因此乘法良定义。

验证结合律时，对三对 $(a,s),(b,t),(c,r)$，先取 $u a=v t$、$\alpha b=\beta r$，其中 $u,\alpha\in D$，再取 $\gamma v=\delta\alpha$，$\gamma\in D$。则 $\gamma v b=\delta\beta r$、$\gamma u a=\delta\alpha t$，两种括号都给出 $[\delta\beta c,\gamma u s]$。由公式直接得到 $[e,e]$ 为单位、$a\mapsto[a,e]$ 为同态、$[e,s]$ 为 $[s,e]$ 的逆，以及 $[a,s]=[e,s][a,e]$。这也保证唯一性，因为公式由 $ua=vt$ 在任何满足这些要求的结构中强制成立。交换时等价条件化为存在 $k\in D$ 使 $kat=kbs$：从原等式乘以另一个分母可取 $k=cs=dt$，反向则取乘子 $kt,ks$，就是通常的交换分式。

**c)** 两分母都为 $e$ 时，等价恰意味着 $sa=sb$ 对某个 $s\in D$ 成立。所以 $\varepsilon$ 单射，当且仅当每个 $s\in S$ 可在等式 $sa=sb$ 中左消去。若 $\varepsilon$ 双射，则每个 $\varepsilon(s)$ 的逆来自 $E$，所以 $s$ 可逆；反之若各 $s$ 已可逆，所有分式来自 $E$，且左乘子可消去。

**d)** 必有 $\bar f([a,s])=f(s)^{-1}f(a)$。若 $cs=dt=w\in D$，则 $f(c)$、$f(d)$ 也可逆，表示式可改写为 $f(w)^{-1}f(ca)$，所以良定义；乘法公式给出同态。若 $f$ 单射，把两个像相等的分式通分到 $w$ 后便推出 $ca=db$，所以 $\bar f$ 单射。

**e)** 在反幺半群用 b) 得右分式 $[a,s]_R$，等价条件为存在 $c,d\in E$ 使 $ac=bd$、$sc=td\in D$。若 $s v=b u$、$u\in D$，则积 $[a,s]_R[b,t]_R=[a v,tu]_R$，表示 $a s^{-1} b t^{-1}$；其典范映射及单位、逆元由 b) 对偶得到，且 $(ES^{-1})^{\mathrm{op}}=S^{-1}(E^{\mathrm{op}})$。左右分式均存在时，两者对把 $S$ 送入可逆元的同态都具 d) 的泛性质，故有彼此为逆的典范同构。

---

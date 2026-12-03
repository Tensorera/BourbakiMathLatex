## 题面

设E是一个幺半群，S是E的一个稳定子集，满足以下性质：

$(\alpha)$ 对所有 $s \in S$ 以及所有 $a \in E$ ，存在 $t \in S$ 与 $b \in E$ 使得 $sb = at$ 。

(β) 对所有 $a, b \in \mathbb{E}$ 以及所有 $s \in \mathbb{S}$ （满足 $sa = sb$ ），存在 $t \in \mathbb{S}$ 使得 $at = bt$ 。

(a) 在 E × S 中用 $(a, s) \sim (b, t)$ 记关系：“存在 S 中的 $s'$ 与 $t'$ 使得 $tt' = ss'$ 且 $as' = bt'$ 。”

证明 $\sim$ 是一个等价关系。我们记 $\overline{\mathbf{E}} = \mathbf{E} \times \mathbf{S}/\sim$ ，用 $as^{-1}$ 表示 $(a, s) (\text{mod } \sim)$ 的等价类，并用 $\varepsilon: \mathbf{E} \to \overline{\mathbf{E}}$ 表示映射 $a \mapsto ae^{-1}$ 。

(b) 证明在 $\overline{\mathbf{E}}$ 上存在一种且仅一种幺半群结构，使得 $\varepsilon$ 是保单位同态，且对所有 $s \in \mathbf{S}$ ， $\varepsilon(s)$ 是可逆的。

(c) 证明 $(\overline{\mathbf{E}},\varepsilon)$ 具有定理 1（第 4 号）中所述的泛性质。

(d) 证明 $\varepsilon$ 是单射当且仅当S中的元素都是可消去的。

## 解答

**原题的反例。** 取 $E$ 为以 $x,y$ 为自由生成元的自由群，$S$ 为 $x,y$ 生成的正词幺半群，含空词 $e$。条件 $(\alpha)$ 可取 $t=e$、$b=s^{-1}a$。条件 $(\beta)$ 由群的消去律成立。按题给关系，$(x,x)\sim(e,e)$、$(e,e)\sim(y,y)$，但 $(x,x)\not\sim(y,y)$，因为任意 $p,q\in S$ 的正词 $xp$ 与 $yq$ 的首字母不同。因此原关系不传递，原题其余各问所用的商集一般无法按这个关系构造。

以下给出保留 $(\alpha),(\beta)$ 的修正及证明。令乘子 $p,q$ 可以属于 $E$，要求共同分母 $sp=tq$ 属于 $S$，且要求 $ap=bq$。用 $\approx$ 表示这个修正后的关系。为使 $[a,e]$ 有意义，先取 $e\in S$。若 $S$ 非空而不含 $e$，可把它添入，条件 $(\alpha),(\beta)$ 仍成立。固定 $h\in S$，每个新分母为 $e$ 的代表元可替换为 $(ah,h)$。比较旧代表元时，若新等式的共同分母为 $e$，将两边同乘 $h$ 即得到共同分母在旧 $S$ 中的证据。因此添入单位元不改变所得商集，此时 $\varepsilon(a)=[ah,h]$。空 $S$ 时，原题指定的 $E\times S$ 为空，若要构造局部化则须先添入 $e$。

**(a)** 反身性用 $p=q=e$，对称性通过交换证据得到。由 $(\alpha)$，任何 $d,d'\in S$ 都有属于 $S$ 的共同右倍数 $dk=d'l$，其中乘子 $k,l$ 可在 $E$ 中取得。设

$$
sp=tq=d,\quad ap=bq,\qquad tu=rv=d',\quad bu=cv
$$

是 $(a,s)\approx(b,t)\approx(c,r)$ 的证据。取上述 $dk=d'l$，则 $tqk=tul$。由 $(\beta)$，可取 $m\in S$ 使 $qkm=ulm$。因此

$$
s(pkm)=r(vlm)=dkm\in S,\qquad
a(pkm)=bqkm=bulm=c(vlm).
$$

这证明传递性。

**(b)** 写 $[a,s]$ 为修正后的等价类。定义

$$
[a,s][b,t]=[ac,tu],\qquad sc=bu,\quad tu\in S.
$$

所需的 $c,u\in E$ 总可由 $(\alpha)$ 选得，其中可先选 $u\in S$。允许 $u$ 取 $E$ 中任何使 $tu\in S$ 的值，证明如下。若另有 $sc'=bu'$ 且 $tu'\in S$，取两分母的共同右倍数 $(tu)p=(tu')q\in S$。由于 $t\in S$，用 $(\beta)$ 得 $v\in S$ 使 $upv=u'qv$。因 $s c p v=s c' q v$，再次用 $(\beta)$ 得 $w\in S$ 使 $cpvw=c'qvw$。于是两个结果的分子和分母分别在右乘 $pvw,qvw$ 后相等，共同分母仍在 $S$ 中。

把第一个代表替换为扩张 $(ax,sx)$（$sx\in S$）。若选择 $(sx)c=bu$，原代表可选 $(xc,u)$，结果相同。把第二个代表替换为 $(bx,tx)$（$tx\in S$）。若选择 $sc=(bx)u$ 且 $(tx)u\in S$，原代表可选 $(c,xu)$，结果也相同。任两个等价代表都有一个共同的这样的扩张，因此乘法与代表无关。

验证结合律时，对 $[a,s],[b,t],[c,r]$ 先取 $sd=bu$、$tu\in S$，再取 $(tu)f=cv$、$rv\in S$。先乘前两个再乘第三个得到 $[adf,rv]$。先乘后两个可用 $t(uf)=cv$ 得到 $[buf,rv]$，再用 $s(df)=buf$ 得到同一类 $[adf,rv]$。

在定义中直接取合适的 $c,u$，得 $[e,e]$ 为单位元，$\varepsilon(a)=[a,e]$ 为保单位元同态，并有

$$
[s,e][e,s]=[s,s]=[e,e],\quad
[e,s][s,e]=[e,e],\quad
[a,s]=[a,e][e,s].
$$

第一式中 $[s,s]=[e,e]$ 的共同分母为 $s$。故 $\varepsilon(s)$ 的逆是 $[e,s]$，每个分数都满足 $[a,s]=\varepsilon(a)\varepsilon(s)^{-1}$。若要求这条分数等式，乘法唯一。由 $sc=bu$、$tu\in S$ 知 $\varepsilon(u)$ 也可逆，故在任何满足要求的结构中，两分数的积必为 $\varepsilon(ac)\varepsilon(tu)^{-1}$。

仅要求题面 (b) 明列的两条条件还不足以保证一个固定商集上的乘法唯一。例如取加法幺半群 $E=S=\mathbb N$，商集可认作 $\mathbb Z$，$\varepsilon$ 为包含。通过交换 $-1,-2$、固定其余整数的置换，把通常加法搬运到同一集合上。新旧群律都使 $\varepsilon$ 成为保单位元同态，并使其像可逆，却不相同。上述分数等式指定了所求的标准结构。

**(c)** 若 $F$ 是任意幺半群，$g\colon E\to F$ 是保单位元同态，且 $g(S)$ 都可逆，则唯一可能的延拓是

$$
\bar g([a,s])=g(a)g(s)^{-1}.
$$

若 $sp=tq\in S$ 且 $ap=bq$，则 $g(p),g(q)$ 分别等于 $g(s)^{-1}g(sp)$、$g(t)^{-1}g(tq)$，均可逆。于是 $g(a)g(s)^{-1}=g(ap)g(sp)^{-1}=g(bq)g(tq)^{-1}=g(b)g(t)^{-1}$，故公式定义良好。由 $sc=bu$、$tu\in S$ 同样得 $g(u)$ 可逆，且 $g(s)^{-1}g(b)=g(c)g(u)^{-1}$，故该公式保持上面的乘法。它保持单位元且 $\bar g\circ\varepsilon=g$。由 (b) 的分数等式，延拓唯一。

**(d)** 若 $\varepsilon$ 单射，则 $sa=sb$ 或 $as=bs$ 都可先应用 $\varepsilon$，再消去可逆的 $\varepsilon(s)$，最后推出 $a=b$。反过来，若 $S$ 中每个元素均可消去，则 $[a,e]=[b,e]$ 的证据给出 $p=q\in S$ 且 $ap=bp$。右消去得 $a=b$。因此标准局部化的 $\varepsilon$ 恰在题给条件下单射。

---

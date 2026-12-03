## 题面

设G是一个群，H是G的一个正规子群，M是一个G-模。由习题10，群G通过共轭作用在Z-模H $^{q}$ (H, M)上；由于子群H的作用是平凡的，因此这些模被赋予了一个Z $^{(G/H)}$ -模的结构。

a) 证明存在一个谱序列E（X，第175页，习题14），收敛到 $\bigoplus_{n} H^{n}(G, M)$ ,

使得 $E_{2}^{pq} = H^{p}(G/H, H^{q}(H, M))$ （考虑 X 第 188 页习题 6, d) 的谱序列，并顾及第 109 页的典范同构 (12)）。

b) 证明存在一个正合序列

$$
0 \to \mathrm{H} ^ {1} (\mathrm{G} / \mathrm{H}, \mathrm{H} ^ {0} (\mathrm{H}, \mathrm{M})) \to \mathrm{H} ^ {1} (\mathrm{G}, \mathrm{M}) \to \mathrm{H} ^ {0} (\mathrm{G} / \mathrm{H}, \mathrm{H} ^ {1} (\mathrm{H}, \mathrm{M})) \to \mathrm{H} ^ {2} (\mathrm{G} / \mathrm{H}, \mathrm{H} ^ {0} (\mathrm{H}, \mathrm{M})) \to \mathrm{H} ^ {2} (\mathrm{G}, \mathrm{M})
$$

利用H'(G, M)在C'(G, M)中的描述来描述该序列的同态。c) 定义一个与a)中类似的用于同调的谱序列。

## 解答

记 $Q=G/H$、$A=\mathbb Z[G]$、$B=\mathbb Z[Q]$。

**(a)** 对 $M$ 有 $B$-线性识别 $\operatorname{Hom}_A(B,M)=M^H$，由求值于 $1$ 给出。$A$ 在 $\mathbb Z[H]$ 上自由，限制内射模仍内射，因为其左伴随诱导函子正合。因此将内射余分解求 $H$-不变元得
$$
\operatorname{Ext}_A^q(B,M)=H^q(H,M).
$$
这个 $B$-模结构由 $g$ 共轭群参数并作用于系数给出，且第 10 题说明 $H$ 的作用平凡。用上一节第 6 题 (d) 的第二谱序列，取 $B$-模 $\mathbb Z$，得到 $E_2^{pq}=H^p(Q,H^q(H,M))$，收敛到 $H^{p+q}(G,M)$。

**(b)** 两个边缘映射是上链的膨胀 $Q\leftarrow G$ 及限制 $H\hookrightarrow G$；因此五项列的首、末映射都是膨胀，中间从 $H^1(G,M)$ 出发的是把交叉同态限制到 $H$。余下的映射可如下写。在 $Q$-不变的类中取交叉同态 $\phi:H\to M$，选截面 $a=s(\bar g)$，并选 $b(a)\in M$ 满足
$$
a\phi(a^{-1}ha)-\phi(h)=(h-1)b(a)\qquad(h\in H).
$$
令 $F(ha)=\phi(h)+h b(a)$，其中 $a=1$ 处取 $b(1)=0$。则 $c=dF$ 在任一参数属于 $H$ 时为零：左参数由 $\phi$ 的交叉同态式，右参数由 $b(a)$ 的定义。由 $dc=0$ 得 $c(x,yh)=c(x,y)$、$c(xh,y)=c(x,hy)$ 及 $c(hx,y)=h c(x,y)$。因 $H$ 正规，这些式子说明 $c$ 从 $Q$ 的 $M^H$ 值二上链膨胀而来。它的类即迁移同态。改变选择对固定 $\phi$ 只加一个从 $M^H$ 值一上链膨胀的余边界；改变 $\phi$ 的代表可用整个 $G$ 上同样的主交叉同态。

这也可直接验证正合：限制是主交叉同态时，从原交叉同态减去相应主项后，它在 $H$ 上为零，遂从 $Q$ 上的 $M^H$ 值交叉同态膨胀。迁移类为零时减去一个膨胀的一上链，可使 $dF=0$，故 $\phi$ 可延拓。最后，若一个标准化的二上循环膨胀为 $dF$，则 $F|_H$ 是交叉同态，且 $dF$ 的混合项为零。这恰给出上面的不变性和迁移构造，故它的类在迁移像中。低次的膨胀单射也由「膨胀的主交叉同态的常数值必须固定于 $H$」得到。

**(c)** 用上一节 Tor 的换环谱序列，有
$$
E^2_{p,q}=\operatorname{Tor}_p^B(\mathbb Z,\operatorname{Tor}_q^A(B,M))
\Longrightarrow \operatorname{Tor}_{p+q}^A(\mathbb Z,M).
$$
在左 $A$-投射分解上计算，$B\otimes_A-$ 就是 $H$-余不变元函子；逐项限制到 $\mathbb Z[H]$ 仍投射。因此内层为 $H_q(H,M)$，由 $G$ 共轭及系数作用给出 $Q$-作用，得到 $E^2_{p,q}=H_p(Q,H_q(H,M))$。

---

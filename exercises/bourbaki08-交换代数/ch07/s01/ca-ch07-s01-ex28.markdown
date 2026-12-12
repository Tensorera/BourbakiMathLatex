## 题面

**第 28 题** ¶

若整闭整环 A 的分式域为 K，且存在一个赋值族 $(v_{\iota})_{\iota \in I}$，它们定义在 K 上，满足性质 $(\mathbf{AK}_{\mathrm{II}})$ 和 $(\mathbf{AK}_{\mathrm{III}})$，且它们的取值群是加法群 Q 的子群，则称 A 具有有限特征且为有理型。证明 A 的高度为 1 的本性赋值族满足 $(\mathbf{AK}_{\mathrm{II}})$ 和 $(\mathbf{AK}_{\mathrm{III}})$。（对所有 $\iota \in I$，令 $p_{\iota}$ 为由满足 $v_{\iota}(x) > 0$ 的 x 组成的 A 的素理想，并令 $V_{\iota}$ 为赋值 $v_{\iota}$ 的环。证明若存在两个指标 $\alpha, \beta$ 使 $p_{\beta} \subset p_{\alpha}$，则 A 是 $V_{\iota}$（其中指标 $\iota \neq \alpha$）的交。为此，反证证明否则存在 $x \in K^{*}$、$y \in p_{\beta}$ 以及两个正整数 r、s，使 $v_{\beta}(x^{r}y^{s}) > 0$、$v_{\alpha}(x^{r}y^{s}) = 0$ 且 $v_{\iota}(x^{r}y^{s}) \geqslant 0$ 对所有 $\iota \in I$ 成立，这与假设矛盾。）

## 解答

忽略平凡赋值，记给出的赋值环为 $V_\iota$，中心为 $\mathfrak p_\iota$。先证题示的删项准则：若 $\alpha\ne\beta$ 且 $\mathfrak p_\beta\subseteq\mathfrak p_\alpha$，则可删去 $V_\alpha$。反之若删去会增大交，可取 $x$ 使 $v_\alpha(x)<0$、其余值非负。取 $0\ne y\in\mathfrak p_\beta$，则 $v_\beta(y),v_\alpha(y)$ 均正。因它们及 $v_\alpha(x)$ 属于有理值群，可选正整数 $r,s$ 使 $r v_\alpha(x)+s v_\alpha(y)=0$。于是 $x^r y^s$ 的所有值非负，属于 $A$；它在 $\beta$ 上为正、在 $\alpha$ 上为零，与中心包含矛盾。

给定任意 $x\notin A$，令 $N$ 为在 $x$ 上取负值的有限指标集。保留 $I\setminus N$，再从 $N$ 选按包含极小的子集 $N_0$ 使交仍等于 $A$。$N_0$ 非空，否则该交会含 $x$。对其中任一 $\alpha$，$\alpha$ 在这个仍表示 $A$ 的族中不可删；由准则，其中心不包含该族中任何其他中心。对该表示在 $\mathfrak p_\alpha$ 处局部化，由习题 26 (d) 的局部化公式，只保留中心包含于 $\mathfrak p_\alpha$ 的赋值，故
$A_{\mathfrak p_\alpha}=V_\alpha$。因此至少有一个秩一本性赋值在 $x$ 上为负。对所有 $x\notin A$ 应用，证明全体秩一本性赋值环的交为 $A$。最后习题 26 (b) 表明每个这样的赋值都等价于原表示中的一个；每个等价类取一个代表，则任一分式只有有限个非零值，故仍为有限特征。

---

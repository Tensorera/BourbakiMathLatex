## 题面

仿拓扑群是指一个群 G ，带有一个满足公理 $(\mathrm{GT}_{\mathbf{I}})(*)$ 的拓扑。

a) 一个滤子 $\mathfrak{B}$ （群 $G$ 上的）是 $e$ 的邻域滤子（对应于使 $G$ 成为仿拓扑群的一个拓扑），当且仅当 $\mathfrak{B}$ 满足公理 $(\mathrm{GV}_{\mathbf{I}})$ 与 $(\mathrm{GV}_{\mathbf{III}})$ ，且 $e \in V$ 对一切 $V \in \mathfrak{B}$ 成立。相应的拓扑则是唯一的；它是豪斯多夫的，当且仅当诸集合 $V.V^{-1}$ （$V$ 取遍 $\mathfrak{B}$ ）的交仅由点 $e$ 组成。

b) 在整数群 $\mathbf{Z}$ 上，设 $\mathbf{V}_n$ 是由 $0$ 与所有整数 $m \geqslant n$ 组成的集合（对每个 $n > 0$ ）。试证诸 $\mathbf{V}_n$ 构成 $0$ 的邻域基本系（对应 $\mathbf{Z}$ 上一个非豪斯多夫拓扑），且带此拓扑的 $\mathbf{Z}$ 是一个仿拓扑群，其中 $\{0\}$ 是闭的。

c) 仿拓扑群 G 是拓扑群，当且仅当对 G 的每个子集 A ，诸集合 AV （或诸集合 VA）的交是 A 的闭包 $\overline{A}$ （当 V 取遍 e 的邻域滤子时）。（为看出条件是充分的，取 A 为 e 的一个开邻域的余集。）

## 解答

**a)** 仿拓扑群的平移是同胚，故共轭保持单位元邻域。乘法在 $(e,e)$ 连续给出 $(\mathrm{GV}_{\mathrm I})$，而每个邻域当然含 $e$。反过来，令 $x$ 的邻域滤子为 $x\mathfrak B=\mathfrak Bx$（由共轭条件）。若 $WW\subset V$，则对每个 $y\in xW$ 有 $yW\subset xV$，从而验证邻域系统的第四公理，其余由滤子及含 $e$ 条件得到。这个拓扑存在且唯一。为证乘法连续，设 $x=au,y=bv$，则 $(ab)^{-1}xy=b^{-1}ubv$。对任给 $V$，先取 $WW\subset V$，再要求 $u\in bWb^{-1}$、$v\in W$，即可使 $xy\in abV$。

两个点 $x,y$ 有不相交的邻域，当且仅当可取同一个 $V\in\mathfrak B$ 使 $xV\cap yV=\varnothing$，因为可以将原有的两个邻域基成员取交。该不相交条件等价于 $x^{-1}y\notin VV^{-1}$。由此得题述 Hausdorff 判据。

**b)** $V_n+V_n\subset V_n$，每个 $V_n$ 含零，共轭条件在交换群自动成立。因此由 a) 得仿拓扑群。$V_n-V_n=\mathbb Z$，故拓扑不 Hausdorff。而 $\bigcap_nV_n=\{0\}$，所以对 $x\ne0$ 可选 $n$ 使 $-x\notin V_n$，即邻域 $x+V_n$ 不含零，故 $\{0\}$ 闭。

**c)** 若是拓扑群，上一题已证。反过来，对任一开单位元邻域 $U$，令 $A=G\setminus U$。因 $e\notin\overline A=A$，假设给出某个 $V$ 使 $e\notin AV$（若用 $VA$，论证相同）。这等价于 $V^{-1}\cap A=\varnothing$，即 $V^{-1}\subset U$。所以取逆在 $e$ 连续；用平移搬到任意点，即得拓扑群。

---

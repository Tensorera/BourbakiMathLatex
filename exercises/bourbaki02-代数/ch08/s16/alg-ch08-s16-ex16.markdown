## 题面

a) 证明同态 $r_{\mathrm{K[X]}/\mathrm{K}} : \mathrm{Br}(\mathrm{K}) \to \mathrm{Br}(\mathrm{K}[\mathrm{X}])$ 诱导一个从 $\mathrm{Br}(\mathrm{K})$ 到 $\mathrm{Br}(\mathrm{K}[\mathrm{X}])$ 的一个直因子的同构。

$^{*}b$ ) 假设体 K 是完满的。证明 $r_{K[X]/K}$ 是一个同构（由曾定理（VIII, 第 360 页，习题 7）推出，$\mathrm{Br}(\mathrm{K}[\mathrm{X}])$ 是诸群 $\mathrm{Br}(\mathrm{L}[\mathrm{X}]/\mathrm{K}[\mathrm{X}])$ 的并，其中 L 取遍 K 的有限次伽罗瓦扩张，然后应用习题 13）。

c) 设 A 是一个正则 Q-代数且是一个整环。证明同态 $r_{\mathrm{A[X]}/\mathrm{A}} : \mathrm{Br}(\mathrm{A}) \to \mathrm{Br}(\mathrm{A}[\mathrm{X}])$ 是双射（利用 b) 与习题 15 证明同态 $\mathrm{Br}(\mathrm{A}[\mathrm{X}]) \to \mathrm{Br}(\mathrm{A})$（由满射 $\mathrm{P} \mapsto \mathrm{P}(0)$ 诱导的）是单射）。\*

$d$ ) 假设 K 的特征为 $p > 0$ 且不是完满的；设 $\theta \in \mathrm{K} - \mathrm{K}^p$。把 $\mathrm{B} = \mathrm{K}[\mathrm{U}]$ 看作一个 K[X]-代数（通过同态 $\rho : \mathrm{K}[\mathrm{X}] \to \mathrm{B}$（由 $\rho (\mathrm{X}) = \mathrm{U}^p - \mathrm{U}$ 确定的））。设 $\sigma$ 是这个 K[X]-代数的满足 $\sigma (\mathrm{U}) = \mathrm{U} + 1$ 的自同构，并设 S 是商 K[X]-代数（B[V]$_{\sigma}$（VIII, 第 11 页）关于双边理想 B($V^{p} - \theta$) 的）。设 L 是一个 K[X]-代数，且是一个交换域。证明若方程 $y^p - y = X$ 在 L 中有一个解，则 S$_{(L)}$ 是 L 上的一个矩阵代数（设 L' = L[t]/($t^{p} - \theta$)；考虑同态 S → End$_{\mathrm{L}}$ (L')，它把 V 映为 t 所定义的乘法 $m_t$，把 U 映为 $m_y$ - D，其中 D 是 L' 的满足 D(t) = t 的 L-导子）。在相反的情形，S$_{(L)}$ 是一个中心单 L-代数；它是一个矩阵代数当且仅当 $\theta$ 是 L 的扩张 L[Y]/($Y^{p} - Y - X$) 中某个元素的范数（应用习题 11）。

由此推出 S 是一个 Azumaya K[X]-代数，并且它在 $\mathrm{Br}(\mathrm{K}[\mathrm{X}])$ 中的类不是来自 $\mathrm{Br}(\mathrm{K})$ 的（取 $L = K(X)$）。

## 解答

a) 求值 $X=0$ 是常数嵌入的左逆；由基变换函子性，Brauer 群上仍是左逆。故常数类构成直因子。

b) 对完美域取代数闭包 $\bar K$，它是可分闭包。Tsen 定理给 $\operatorname{Br}(\bar K(X))=0$，而 §15 的注入适用于 $\bar K[X]$，故 $\operatorname{Br}(\bar K[X])=0$。Azumaya 模型及分裂矩阵的同构由有限个系数描述（$\bar K[X]$ 上有限投射自由），所以任一 $K[X]$ 类在某个有限 Galois $L[X]$ 上已分裂。$L[X]/K[X]$ 满足习题 13 的条件（域扩张的基变换，且 $L[X]$ 是 PID），而 $L[X]^\times=L^\times$。故相对同调识别使 $\operatorname{Br}(L[X]/K[X])$ 与 $\operatorname{Br}(L/K)$ 同构，且同构由常数扩张给出。取这些相对群之并即得。

c) 设 $K$ 为 $A$ 分式域。若一个类在 $X=0$ 为零，其在 $K[X]$ 上亦特化为零。$K$ 特征零，b) 使其在 $K[X]$ 上为零，故在 $K(X)$ 上为零。$A[X]$ 正则，由习题 15 得原类为零。结合求值左逆即得双射。

d) 关系式为 $VU=(U+1)V,\ V^p=\theta,\ U^p-U=X$，用首一关系可见 $S$ 是秩 $p^2$ 的自由 $K[X]$-模。若 $y^p-y=X$ 在 $L$ 有解，令 $L'=L[t]/(t^p-\theta)$。导子 $D(t^j)=jt^j$ 良定义，$D^p=D$ 且 $Dm_t-m_tD=m_t$。取 $V=m_t,\ U=m_y-D$，正好满足上述关系。$U$ 在 $1,t,\ldots,t^{p-1}$ 上有互异特征值 $y-j$，故其多项式包含各坐标投影；$m_t$ 将这组基循环移位，末端系数 $\theta$ 非零，从而生成所有矩阵单位。维数相同，得 $S_L\simeq\mathbf M_p(L)$。

若方程无根，Artin–Schreier 多项式不可约：在分裂域的根由加 $\mathbf F_p$ 互换，Galois 群是该素数阶群的非平凡子群。于是 $S_L$ 恰为这一循环扩张与参数 $\theta$ 的循环代数，按习题 11 中心单且恰在参数是范数时分裂。所有剩余域纤维因而中心单，有限自由模上的 Azumaya 乘法判准可逐极大理想检验，故 $S$ Azumaya。$X=0$ 时已有根，故若 $[S]$ 来自常数只能为零。实际在 $L=K(X)$ 不分裂：在 $X$ 的无穷远赋值处，$X$ 的阶为 $-1$，不能是 $y^p-y$（若有负阶，后者阶为 $p$ 的倍数）。扩张在这一处全分歧，因为任一延伸赋值下 $v(y)=-1/p$，所以剩余域仍为 $K$。若 $\theta$ 是范数，赋值为零迫使取范数的元素是单位，而全分歧扩张的单位范数模极大理想为其剩余类的 $p$ 次幂。这与 $\theta\notin K^p$ 矛盾。

---

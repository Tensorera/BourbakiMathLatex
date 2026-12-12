## 题面

**a)** 设 M 与 N 是 $A_Q$-模；对 $s \in \operatorname{Som}(Q)$，令 $M_s=Mx_s$，$N_s=Nx_s$。对 $\varphi = (\varphi_s)_{s \in \operatorname{Som}(Q)}$ 与 $f \in \operatorname{Fl}(Q)$，如下定义映射 $\theta_f(\varphi): Mx_{o(f)} \to Nx_{t(f)}$

$$
\theta_ {f} (\varphi) (m) = \varphi_ {o (f)} (m) x _ {f} - \varphi_ {t (f)} (m x _ {f}).
$$

证明映射

$$
\theta \colon \prod_ {s \in \operatorname{Som} (\mathrm{Q})} \operatorname{Hom} _ {k} \left(\mathrm{M} _ {s}, \mathrm{N} _ {s}\right)\rightarrow \prod_ {f \in \operatorname{Fl} (\mathrm{Q})} \operatorname{Hom} \left(\mathrm{M} _ {o (f)}, \mathrm{N} _ {t (f)}\right)
$$

$\varphi\mapsto(\theta_{f}(\varphi))_{f\in\mathrm{Fl}(Q)}$ 是线性的。

**b)** 证明 $\operatorname{Ker}(\theta)$ 同构于 $\operatorname{Hom}_{\mathrm{A}_{\mathrm{Q}}}(\mathrm{M},\mathrm{N})$，且 $\operatorname{Coker}(\theta)$ 同构于 $\operatorname{Ext}_{\mathrm{A}_{\mathrm{Q}}}^{1}(\mathrm{M},\mathrm{N})$。证明 $\operatorname{Ext}_{\mathrm{A}_{\mathrm{Q}}}^{p}(\mathrm{M},\mathrm{N}) = 0$（对每个整数 $p \geqslant 2$）。

**c)** 设 k 是一个交换域且箭图 Q 是有限的。若 M 与 N 是有限维 k-向量空间，则 $\operatorname{Ext}_{\mathrm{A}_{\mathrm{Q}}}^{p}(\mathrm{M},\mathrm{N})$ 对每个整数 $p \geqslant 0$ 是一个有限维 k-向量空间，且当 $p \geqslant 2$ 时为零，并有

$$
\begin{array}{l} \dim_ {k} (\mathrm{Hom} _ {\mathrm{A} _ {\mathrm{Q}}} (\mathrm{M}, \mathrm{N})) - \dim_ {k} (\mathrm{Ext} _ {\mathrm{A} _ {\mathrm{Q}}} ^ {1} (\mathrm{M}, \mathrm{N})) \\ = \sum_ {s \in \mathrm{Som} (\mathrm{Q})} \dim (\mathrm{M} _ {s}) \dim (\mathrm{N} _ {s}) - \sum_ {f \in \mathrm{Fl} (\mathrm{Q})} \dim (\mathrm{M} _ {o (f)}) \dim (\mathrm{N} _ {t (f)}). \end{array}
$$

$d$) 设 $k$ 是一个交换域。证明对 Q 的每一对顶点 $(u,v)$，向量空间 $\mathrm{Ext}_{\mathrm{A_Q}}^1 (k(u),k(v))$ 的维数等于 Q 中以 $v$ 为起点、$u$ 为终点的箭的集合的基数。

## 解答

用标准道路代数及局部单位模约定。

**a)** 两项都是对 $\varphi$ 的 $k$-线性运算，故 $\theta$ 线性。

**b)** $\ker\theta$ 是所有和各箭作用交换的逐顶点映射，它们正是道路代数模态射。若 $k$ 为域，更一般若各 $M_s$ 为投射 $k$-模，习题 8(c) 是投射分解。应用 $\operatorname{Hom}_{A_Q}(-,N)$，用 $\operatorname{Hom}_{A_Q}(P(s),N)=Nx_s$，所得两个积之间的微分恰为 $\theta$。于是余核为 $\operatorname{Ext}^1$，更高的 Ext 为零。一般交换 $k$ 无此结论：取单顶点无箭、$k=\mathbf Z/4\mathbf Z$、$M=N=k/(2)$，则目标积为零，而由反复乘以 $2$ 的自由分解可得 $\operatorname{Ext}_k^p(M,N)\cong k/(2)$ 对所有 $p\ge1$。

**c)** 在题给有限情形，两个积为有限维空间。由 (b) 的四项正合列取交错维数，得顶点项和箭项之差正等于题式左边，并给出全部有限维及消失断言。

**d)** 对右模按 (a) 的次序取 $M=k(u),N=k(v)$，两模的箭作用均为零，故微分为零，得到
$$
\operatorname{Ext}^1_{A_Q}(k(u),k(v))\cong\prod_{f:\,o(f)=u,\ t(f)=v}k .
$$
所以方向是从 $u$ 到 $v$，题面颠倒了。箭有限时维数等于其条数。任意无限箭集应保留乘积公式，不能把维数等同于箭基数；例如从 $u$ 到 $v$ 可数多箭且 $k=\mathbf F_2$ 时，乘积不可数，而可数维的有限域向量空间可数。

---

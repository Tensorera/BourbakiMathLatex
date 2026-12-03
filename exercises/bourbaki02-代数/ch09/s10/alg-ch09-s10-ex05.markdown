## 题面

采用第 1、2 小节及习题 2 的记号，设 $\Phi$ 的指数为 1，换言之，$\delta$ 是 A 中的平方元 $\gamma^{2}$ ；用 D $_{1}$ 、D $_{2}$ 表示 E 的迷向直线，它们分别包含向量 $e_{1}-\frac{1}{\gamma}e_{2}$ 与 $e_{1}+\frac{1}{\gamma}e_{2}$ 。

a) 证明旋转群 $O^{+}$ 同构于域 A 的乘法群 A\*。

b) 对每个角 $\theta \in \mathfrak{A}_1$ ，令 $e_w(\theta) = c_w(h_1(\theta)) + \gamma s_w(h_1(\theta))$ 。证明 $\theta \to e_w(\theta)$ 是 $\mathfrak{A}_1$ 到群 $A^*$ 上的一个同构。

c) 设 D 与 D′ 为任意两条直线，并令 $\varphi = (\widehat{\mathbf{D},\mathbf{D}^{\prime}})$ 。证明交比 $\left[ \begin{array}{cc}\mathrm{D}_{1} & \mathrm{D}_{2}\\ \mathrm{D}^{\prime} & \mathrm{D} \end{array} \right]$ （第 II 章，第 2 版，附录 III，习题 5）等于 $e_w(\overline{d} (\varphi))$ （“拉盖尔公式”）。（注意 D1 与 D2 在任何正相似变换下不变，并利用第 II 章第 2 版附录 III 的习题 4 c)，化归到 D = Ae1 的情形。）

## 解答

**(a, b)** 写 $w(e_1)=e_2$、$w(e_2)=\delta e_1$。在 $\delta=\gamma^2$ 时，$a+bw\mapsto(a+\gamma b,a-\gamma b)$ 是从 $A(\Phi)$ 到 $A\times A$ 的代数同构，范数是两分量之积。于是范数一元恰为 $(t,t^{-1})$（$t\in A^*$），第一分量给出所求旋转群同构。与 $h_1$ 复合就是 $e_w$。

**(c)** 此处 $D,D'$ 应为非迷向直线，否则角 $\varphi$ 未定义。令 $p=e_1-e_2/\gamma$、$q=e_1+e_2/\gamma$，给出两条固定迷向线。它们的特征值对 $w$ 分别是 $-\gamma,\gamma$。利用相似变换把 $D$ 送到 $Ae_1=A(p+q)$，不改交比或角。写 $v=a+bw$ 送这条线到 $D'$，则 $D'$ 在 $p,q$ 的系数之比（第二除以第一）为 $(a+\gamma b)/(a-\gamma b)$，按第二章的定义恰是所标交比。另一方面，$d([v])=v/\bar v$ 的第一分量也是同一比值。若 $D=D'$，此公式仍给出自然延拓值 $1$。

---

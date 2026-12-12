## 题面

**第 4 题**

**(a)** 设 $q$ 是 $\mathbf{R}^3$ 上符号为 (1, 2) 的二次型. 令 $\mathbf{P}$ 为满足  的 $m \in \mathbf{R}^3$ 的集合. 则 $q(m) > 0$$\mathbf{P}$ 是两个不交凸锥 $\mathbf{C}$ 和 $-\mathbf{C}$ 的并. 若 $s \in \mathbf{SO}(q)$, 则或者 $s(\mathbf{C}) = \mathbf{C}$ 且 $s(-\mathbf{C}) = -\mathbf{C}$, 或者 $s(\mathbf{C}) = -\mathbf{C}$ 且 $s(-\mathbf{C}) = \mathbf{C}$. 令 $\mathbf{SO}^{+}(q)$ 为满足  的 $s \in \mathbf{SO}(q)$ 的集合. 则 $s(\mathbf{C}) = \mathbf{C}$$\mathbf{SO}^{+}(q)$ 是 $\mathbf{SO}(q)$ 的开正规子群, 且在 $\mathbf{SO}(q)$ 中的指数为 2 .

**(b)** 仿照练习 3 的方法, 定义一个从 $\mathbf{SL}(2,\mathbf{R})$ 到 $\mathbf{SO}^{+}(q)$ 的满射态射, 其核为 $\{I, - I\}$ . 推出实李群 $\mathbf{SO}^{+}(q)$ 同构于实李群 $\mathbf{SL}(2,\mathbf{R}) / \{I, - I\}$ .

**(c)** 对于 $(\xi, \eta) \in \mathbf{C}^2$ 和 $(\xi', \eta') \in \mathbf{C}^2$, 令 $f((\xi, \eta), (\xi', \eta')) = \xi \bar{\xi}' - \eta \bar{\eta}'$ . 证明由  定义的 $\mathbf{SL}(2, \mathbf{C})$ 的内自同构将 $\frac{1}{\sqrt{2}} \begin{pmatrix} 1 & -i \\ -i & 1 \end{pmatrix}$$\mathbf{SU}(f)$ 映到 $\mathbf{SL}(2, \mathbf{R})$ .

## 解答

**(a)** 在线性坐标中可令 $q(t,x,y)=t^2-x^2-y^2$。$q>0$ 的两部分分别是 $t>\sqrt{x^2+y^2}$ 与其相反锥，由三角不等式均凸且连通，正是两个连通分支。正交变换必置换这两分支。保留分支的群是这个置换同态的核，又是开集（查看某个固定锥内点的像即可）。$\operatorname{diag}(-1,-1,1)$ 属于 $\mathrm{SO}(q)$ 且交换两个锥，故指数为二，且正规。

**(b)** 将该二次型识别为实对称二阶矩阵上的 $q(m)=\det m$；正锥的一支取正定矩阵。映射 $s\mapsto(m\mapsto sms^t)$ 正是上一题的实版本，保行列式、保正锥、保定向，且含相同的核 $\{I,-I\}$。设 $T\in\mathrm{SO}^+(q)$，则它把正锥闭包上的非零秩一矩阵 $E_{11},E_{22}$ 送到非零半正定秩一矩阵，因而可写为 $u u^t,v v^t$，其中 $u,v$ 为实列。其拼合的行列式平方为 $1$；改一列符号使之为 $1$。按上一题在非退化平面上的论证，$T$ 即此矩阵的像。再由维数三及有限核得到 étale 的双射商态射，即所称李群同构。

**(c)** 令 $J=\begin{pmatrix}0&1\\1&0\end{pmatrix}$，$A=(I-iJ)/\sqrt2$。对于行列式为一的 $s$，保持题给厄米型等价于 $s=\begin{pmatrix}a&b\\\bar b&\bar a\end{pmatrix}$，这是将 $s^{-1}=\operatorname{diag}(1,-1)s^*\operatorname{diag}(1,-1)$ 与逆矩阵公式比较所得；也即 $s=J\bar s J$。因为 $\bar A J=iA$，这一条件恰等价于 $\overline{A s A^{-1}}=A s A^{-1}$。又 $\det A=1$，故共轭将 $\mathrm{SU}(f)$ 恰映到 $\mathrm{SL}(2,\mathbb R)$。

---

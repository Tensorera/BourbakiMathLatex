## 题面

令 D 为行列式为 1 的 $\mathbf{R}^{3}$ 的位移群，即 $\mathbf{SO}(3,\mathbf{R})$ 与平移群 T 的半直积。采用 Exer. 9 的记号 $\sigma(\varphi,\psi,\theta)$，并以 $t(\xi,\eta,\zeta)$ 表示平移向量为 $(\xi,\eta,\zeta)$ 的平移。

**a)** 令 H 为 D 中保持 $\mathbf{R}e_{3}$ 稳定并保持 $\mathbf{R}e_{3}$ 上定向的闭子群。证明 H 是平移群 $t(0,0,\zeta)$ 与旋转群 $\sigma(\omega,0,0)$ 的乘积。由此推出，齐性空间 E = D/H（可将其与 $\mathbf{R}^{3}$ 的定向仿射直线空间识别）具有一个在 D 下不变的测度，且除相差一个常数因子外只有一个。（使用 Exer. 5 a)。

**b)** 令 $\mathbf{E}_1$ 为 $\mathbf{E}$ 中由不垂直于 $e_3$ 的定向直线构成的开子空间；这样的定向直线可由其交点的坐标 $\xi', \eta'$（交点位于 $\mathbf{R}e_{1} + \mathbf{R}e_{2}$），以及方向向量的坐标 $(\sin \varphi \sin \theta, -\cos \varphi \sin \theta, \cos \theta)$ 确定。证明 $E_{1}$ 上在 D 下不变的测度由下式给出：

$$
\sin \theta | \cos \theta | d \xi^ {\prime} d \eta^ {\prime} d \varphi d \theta .
$$

## 解答

**(a)** 写位移为 $x\mapsto Rx+a$。保持 $e_3$ 轴的正向，当且仅当 $Re_3=e_3$ 且 $a$ 在该轴上。固定 $e_3$ 的旋转为绕该轴转动的 $\sigma(\omega,0,0)$，它们与轴向平移交换，故 $H\simeq\mathrm{SO}(2)\times\mathbf R$。$H$ 幺模，$D$ 由第 5(a) 题幺模，商测度定理给 $D/H$ 上的非零 $D$-不变测度比例唯一。$D$ 在有向仿射直线上传递，轴的稳定子恰为 $H$，从而得到所给识别；拓扑也可用单位方向与离原点最近的直线上点的坐标验证。

**(b)** 有向线用单位方向 $v$ 与最近点 $b\in v^\perp$ 表示。以球面积测度 $d\sigma(v)$ 和各平面 $v^\perp$ 的欧氏面积 $db$ 定义
\[
d\sigma(v)\,db.
\]
局部选正交坐标可见它是 Radon 测度。旋转同时把 $v,b$ 等距送到 $Rv,Rb$；平移在每个固定方向的平面上把 $b$ 加上相应的正交投影，故该测度在 $D$ 下不变，因唯一性就是所求测度的一种归一。

当 $v_3\ne0$，线和水平面的交点为 $w=(\xi',\eta',0)$，故 $b$ 是 $w$ 向 $v^\perp$ 的正交投影。这一平面线性同构的面积尺度为 $|v_3|$：两个坐标向量的投影叉积同 $v$ 的内积等于 $(e_1\times e_2)\cdot v=v_3$，因为投影只添去沿 $v$ 的部分。又题给方向的球面积密度为 $\sin\theta\,d\theta\,d\varphi$。因此全测度在该开坐标域上的限制为 $\sin\theta|\cos\theta|\,d\xi'\,d\eta'\,d\varphi\,d\theta$。这正是全局不变测度的局部表达；方向两极的参数重合落在零测集。

---

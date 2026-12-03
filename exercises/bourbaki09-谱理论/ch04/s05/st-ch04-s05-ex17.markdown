## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

对 I =]0, 1[ 上的拉普拉斯算子进行分类。

## 解答

按本书定义，$I=(0,1)$ 上的拉普拉斯算子是测试函数域上 $-d^2/dx^2$ 的自伴扩张。所有这些扩张由 $U(2)$ 参数化。对 $f\in H^2(0,1)$，定义
$$
\Gamma_0 f=(f(0),f(1)),\qquad \Gamma_1 f=(f'(0),-f'(1)).
$$
对每个 $U\in U(2)$，相应算子为
$$
\Delta_U f=-f'',\qquad
\operatorname{dom}\Delta_U=
\{f\in H^2(0,1):\ \Gamma_0 f-i\Gamma_1 f=U(\Gamma_0 f+i\Gamma_1 f)\}.
$$

为证分类，记最初的测试函数算子为 $T_0$。分布伴随给出 $T_0^*f=-f''$，域为 $H^2(0,1)$：若 $f,f''\in L^2$，对 $f''$ 作两次积分后余下仿射函数，故 $f'\in L^2$。最小闭算子的域是四个端点迹全零的子空间。事实上图范数与 $H^2$ 范数等价，写 $f=a+bx+G$，其中 $G(x)=\int_0^x(x-t)f^{\prime\prime}(t)\,dt$ 的 $H^2$ 范数由 $\|f^{\prime\prime}\|_2$ 控制，再由 $\|a+bx\|_2$ 控制 $|a|+|b|$；四迹为零的函数可零延拓到 $H^2(\mathbb R)$，将支撑稍向区间内压缩后再光滑化，得到 $\mathcal D(I)$ 的 $H^2$ 逼近。反向由迹连续性。

对 $f,g\in H^2$，两次分部积分给出
$$
\langle f,T_0^*g\rangle-\langle T_0^*f,g\rangle
=\langle\Gamma_0f,\Gamma_1g\rangle-\langle\Gamma_1f,\Gamma_0g\rangle.
$$
四项迹可由三次多项式任意指定，故所有中间算子域由 $\mathbb C^2\oplus\mathbb C^2$ 的边界子空间参数化。其伴随对应于这个边界形式的正交子空间，自伴性等价于子空间等于其正交空间。置 $p=\Gamma_0+i\Gamma_1$、$q=\Gamma_0-i\Gamma_1$，边界形式乘以 $2i$ 变为 $\langle p_f,p_g\rangle-\langle q_f,q_g\rangle$。与正交空间相等的子空间为二维，且投影到 $p$ 分量单射（若 $p=0$，则等长条件迫使 $q=0$），故是某个映射 $q=Up$ 的图。等长条件正是 $U$ 酉；反过来每个酉矩阵给出此类子空间。这也证明了参数唯一性。

---

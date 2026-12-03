## 题面

设 A 为一个伪环，其中 A 的每个加法子群都是 A 的左理想。

(a) 若 $\mathbf{A}$ 是一个环，则 $\mathbf{A}$ 典范同构于 $\mathbf{Z} / n\mathbf{Z}$ ，其中 $n$ 为某个适当的整数。

(b) 如果 A 没有单位元且每个非零元素都是可消去的，则 A 同构于 Z 的一个伪子环。

## 解答

**(a)** 加法循环子群 $\mathbf Z1$ 是左理想且含 $1$，所以含每个 $a=a1$，即等于 $A$。典范环同态 $\mathbf Z\to A$ 因而满射，核为某个 $n\mathbf Z$（包含 $n=0$ 的情形），给出所求同构。

**(b)** 先证明加法无挠。若存在非零 $y$ 有有限加法阶 $d>1$，则对任意 $a\in A$，$(da)y=a(dy)=0$，由右消去知 $da=0$。若 $d=rs$ 合数，其中 $1<r,s<d$，则 $ry,sy$ 非零，但其积为 $d\,y^2=0$，与消去性矛盾。故 $d=p$ 是素数。由于 $\mathbf Z y$ 是左理想，$y^2=ky$。$y^2\ne0$，故可取整数 $m$ 使 $mk\equiv1\bmod p$。于是 $u=my$ 满足 $uy=yu=y$。对任意 $x$，$(xu)y=xy$ 及 $y(ux)=yx$，分别消去右、左的 $y$，便得到 $xu=ux=x$，与无单位元矛盾。

现在固定非零 $y$。对每个 $a\in A$，由 $\mathbf Zy$ 是左理想且 $y$ 的加法阶无穷，有唯一整数 $\lambda(a)$ 满足 $ay=\lambda(a)y$。由分配律，$\lambda(a+a')=\lambda(a)+\lambda(a')$。由结合律，
$$
(aa')y=a(a'y)=\lambda(a')ay=\lambda(a)\lambda(a')y,
$$
故 $\lambda$ 也保持乘法。若 $\lambda(a)=0$，由 $ay=0$ 和右消去得 $a=0$。所以 $\lambda$ 将 $A$ 同构到 $\mathbf Z$ 的一个伪子环。

---

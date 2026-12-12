## 题面

设 $\Gamma$ 是一个真 $^{1}$ 闭凸锥（在 $\mathbf{R}^{n}$ 中）。证明映射 $(x,y)\mapsto x+y$ （$\Gamma\times\Gamma$ 到 $\Gamma$ 中的）是逆紧的。由此推出，$\Gamma$ 上任意两个测度关于映射 $(x,y)\mapsto x+y$ 都是可卷积的。

## 解答

这里「真」指 $\Gamma\cap(-\Gamma)=\{0\}$。设 $K\subset\Gamma$ 紧。若某列 $x_j,y_j\in\Gamma$ 满足 $x_j+y_j\in K$ 而 $r_j=\max(\|x_j\|,\|y_j\|)\to\infty$，可取子列使 $(x_j/r_j,y_j/r_j)\to(u,v)$。闭性给出 $u,v\in\Gamma$，且 $\max(\|u\|,\|v\|)=1$，有界性却给出 $u+v=0$。这与锥的真性矛盾。故加法的逆像为闭有界集，从而紧。任意两测度 $\mu,\nu$ 的变差乘积测度 $|\mu|\otimes|\nu|$ 在每个这样的逆像上有限，所以加法可推前 $\mu\otimes\nu$，即二者可卷积。

---

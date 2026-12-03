## 题面

我们沿用习题 5 的记号；进一步假设 A 是交换的，复形 C 与 $\mathbf{C}^{\prime}/\mathbf{B}(\mathbf{C}^{\prime})$ 是平坦的，并且存在 A 的一个理想 m，满足 $\delta(\mathbf{C}) \subset \mathfrak{m}\mathbf{C}$ 与 $\bigcap_{n} (\mathbf{B}(\mathbf{C}) + \mathfrak{m}^{n}\mathbf{C}) = \mathbf{B}(\mathbf{C})$ （若 A 是带极大理想 m 的局部诺特环且 $C_{n}$ 对每个 n 都是有限生成的 A-模，则最后一个条件总满足（参见 AC，III，§ 3，n° 3，命题 6））。然后证明 $s\theta^{-1}$ 是 $C^{\prime}$ 的一个分裂。

（平坦性假设蕴含 $\operatorname{Im}(d + \delta) \cap \mathfrak{m}^n\mathbf{C} = (d + \delta)\, (\mathfrak{m}^n\,\mathbf{C})$ 对所有 $n$ 成立；若 $x \in \mathbf{Z}(\mathbf{C})$ ，通过归纳构造元素 $y_n \in \mathbf{C}$ , $z_n \in \mathbf{Z}(\mathbf{C}) \cap \mathfrak{m}^n\mathbf{C}$ ，使得 $\delta(x) = \theta d(y_n) + \delta(z_n)$ 。利用习题 5 a) 得出结论。）

## 解答

设 $D=d+\delta$。对正合列 $0\to B(C')\to C\to C/B(C')\to0$ 模 $\mathfrak m^n$ 约化，商的平坦性给出 $B(C')\cap\mathfrak m^n C=\mathfrak m^n B(C')=D(\mathfrak m^n C)$。

取 $x\in Z(C)$，初始令 $z_0=x,y_0=0$。若 $\delta x=\theta dy_n+\delta z_n$ 且 $z_n\in Z(C)\cap\mathfrak m^nC$，则 $\delta z_n=Dz_n$ 属于 $B(C')\cap\mathfrak m^{n+1}C$。取 $v\in\mathfrak m^{n+1}C$ 使 $Dv=\delta z_n$，令 $y_{n+1}=y_n+v$，$z_{n+1}=(1-sd)v$。恒等式 $Dv=\theta dv+\delta z_{n+1}$ 给出归纳。故 $\theta^{-1}\delta x$ 属于每个 $B(C)+\mathfrak m^{n+1}C$，从而属于 $B(C)$。应用习题 5 a)。

---

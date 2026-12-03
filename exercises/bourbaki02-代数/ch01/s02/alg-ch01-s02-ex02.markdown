## 题面

设 $\mathsf{T}$ 是 E 上一个处处有定义的律。

(a) 要使 $\top$ 是结合的，必要且充分的是：每个左平移 $\gamma_{x}$ 与每个右平移 $\delta_{y}$ 在 E 到 E 的映射所成的集合中（配备律 $f \circ g$ ）都可交换。

(b) 假设 E 有单位元。要使 T 是结合的且交换的，必要且充分的是：映射 $(x,y)\mapsto x\top y$ 是广群 $E\times E$ 到广群 E 中的一个态射。

## 解答

**(a)** 对任意 $x,y,z\in E$，

$$
(\gamma_x\circ\delta_y)(z)=x\top(z\top y),\qquad
(\delta_y\circ\gamma_x)(z)=(x\top z)\top y.
$$

映射相等当且仅当它们在每个 $z$ 上取值相等。对所有 $x,y$ 应用此结论即得所求。

**(b)** 写 $xy=x\top y$。乘法映射是态射当且仅当 $(xz)(yt)=(xy)(zt)$ 对所有 $x,y,z,t$ 成立。若律结合且交换，则两边都是 $xyzt$。反过来，令 $x=t=e$ 得 $zy=yz$，令 $z=e$ 得 $x(yt)=(xy)t$，分别给出交换律和结合律。

---

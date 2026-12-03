## 题面

设 $\top$ 是集合 E 上的一个结合且交换的合成律。设 $n$ 为整数 $>0$ 。映射 $x \mapsto \frac{n}{\top} x$ 是 E 到 E 中的一个态射。

## 解答

记 $P_n(x)=\frac{n}{\top}x$，即 $n$ 个 $x$ 的合成。由结合性有 $P_{n+1}(x)=P_n(x)\top x$。$P_1$ 是恒等映射，故保持合成。若 $P_n$ 保持合成，则对任意 $x,y\in E$，由结合性与交换性，

$$
\begin{aligned}
P_{n+1}(x\top y)
&=P_n(x\top y)\top(x\top y)\\
&=(P_n(x)\top P_n(y))\top(x\top y)\\
&=(P_n(x)\top x)\top(P_n(y)\top y)\\
&=P_{n+1}(x)\top P_{n+1}(y).
\end{aligned}
$$

归纳得到每个正整数 $n$ 对应的 $P_n$ 都是态射。

---

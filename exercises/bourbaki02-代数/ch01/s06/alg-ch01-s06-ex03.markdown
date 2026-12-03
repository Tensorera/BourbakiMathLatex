## 题面

定义扩张（参见§5，习题 10）

$$
\mathbf {Z} / 2 \mathbf {Z} \times \mathbf {Z} / 2 \mathbf {Z} \rightarrow \mathfrak {A} _ {4} \rightarrow \mathfrak {A} _ {3}
$$

$$
\mathbf {Z} / 2 \mathbf {Z} \times \mathbf {Z} / 2 \mathbf {Z} \rightarrow \mathfrak {S} _ {4} \rightarrow \mathfrak {S} _ {3}.
$$

证明这些扩张都是非平凡的，第一个扩张有一个截面，而第二个没有。

## 解答

设 $V\lhd\mathfrak S_4$ 为由单位元及三个双对换组成的四元群。按 §5 第 10 题，共轭给出满射 $\mathfrak S_4\to\operatorname{Aut}(V)\simeq\mathfrak S_3$，核为 $V$。取其在 $\mathfrak A_4$ 上的限制，像为 $\mathfrak S_3$ 的三阶子群 $\mathfrak A_3$，核还是 $V$，由此得到题中的两个扩张。

两者都不是平凡扩张。否则存在截面的像逐元素中心化 $V$，但 $C_{\mathfrak S_4}(V)=V$，故此像在商群中的投影平凡，不能是非平凡商群的截面。

题面末句对第二个扩张的断言有误。点 $4$ 的稳定子 $L\simeq\mathfrak S_3$ 与 $V$ 的交平凡，因为三个非平凡双对换都不固定 $4$。商映射限制在 $L$ 上是单射，按阶数也是满射，故其逆就是第二个扩张的截面。限制到 $L\cap\mathfrak A_4=\langle(123)\rangle$ 同样得到第一个扩张的截面。

---

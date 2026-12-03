## 题面

设环 A 和 B 如 §1 习题 7 中所定义，令 M 为一个 A-模；证明 M 是有限生成的（相应地，自由的、投射的）当且仅当 $M \otimes_{A} B$ 是有限生成的（相应地，自由的、投射的）。

## 解答

§1 习题 7 的 $B=A\times E$ 有环同态 $i:A\to B,\ a\mapsto(a,0)$ 与 $p:B\to A,\ (a,e)\mapsto a$，且 $p i=\operatorname{id}_A$。标量扩张对任何环同态均保有限生成、自由、投射：有限生成模的生成元的像生成扩张，扩张与任意直和相容并送秩一自由模到秩一自由模，而投射模是自由模的直和因子，分裂映射扩张后仍分裂。故从 $M$ 的相应性质可推出 $M\otimes_A B$ 的性质。

反向，沿 $p$ 再次扩张。张量积的结合性及 $pi=\operatorname{id}_A$ 给出
$$
(M\otimes_A B)\otimes_B A\simeq M\otimes_A A\simeq M
$$
作为 $A$-模。所需性质沿 $p$ 扩张仍被保留，故反向成立。这里按题面的右模次序书写；若取左模，相应写 $A\otimes_B(B\otimes_A M)\simeq M$。

---

## 题面

**第 15 题**

设 A 是 Noether 环，E 是有限生成 A-模，F 是 E 的子模，m 是 A 的理想。要使 F 在 E 中对于 m-进拓扑是闭的，必须且只需 $p + m \neq A$ 对每个理想 $p \in \text{Ass}(E/F)$ 成立。（化归到 F = 0 的情形，用第 III 章，§3，第 2 节，命题 5 的推论，并把第 1 节命题 2 的推论 2 应用于元素 $1 + m$ ，其中 $m \in m$ 。）

## 解答

令 $N=E/F$，带商拓扑亦即 $\mathfrak m$-进拓扑。$F$ 闭等价于 $N$ 分离。Krull 交公式表明 $\bigcap_n\mathfrak m^nN$ 是被某个 $1-t$（$t\in\mathfrak m$）消去的元素所成的子模。因此分离性等价于每个 $1-t$ 在 $N$ 上单射。由第 1 目命题 2 的倍乘判据，这等价于对每个 $\mathfrak p\in\operatorname{Ass}(N)$，均有 $(1+\mathfrak m)\cap\mathfrak p=\varnothing$。后者正等价于 $\mathfrak p+\mathfrak m\ne A$。

---

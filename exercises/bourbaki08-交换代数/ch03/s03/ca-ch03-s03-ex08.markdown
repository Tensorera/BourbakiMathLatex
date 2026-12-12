## 题面

**第 8 题** ¶

设 A 为 Noether 半局部环，n 为其幂零根（即 A 的最大幂零理想），m 为其 Jacobson 根。证明若 A（带 m-进拓扑）满足 A/n 完备，则 A 完备。（将其化约到 n 由满足 $c^{2} = 0$ 的单个元素 c 生成的情形；使用一般拓扑，第 III 章，第 3 节，习题 9，将其化约到证明 n = Ac 完备，并使用 n 是 (A/n)-模这一事实。）

## 解答

因 $A$ Noether，$\mathfrak n$ 幂零，例如 $\mathfrak n^r=0$。每个 $\mathfrak n^i/\mathfrak n^{i+1}$ 是完备 Noether 环 $A/\mathfrak n$ 上的有限生成模，故其 $\mathfrak m$-进拓扑完备（有限模的完备化定理）。Artin–Rees 引理使这里的进拓扑与从 $A/\mathfrak n^{i+1}$ 诱导的拓扑一致。对 Hausdorff 拓扑群的短正合列，若闭子群和商都完备，则中项完备：一个 Cauchy 滤基在商中先有极限，平移后其像趋零，每个小邻域都可从子群内用代表逼近，给出子群中的 Cauchy 滤基并由其极限得到原极限。对
$$
0\to\mathfrak n^i/\mathfrak n^{i+1}\to A/\mathfrak n^{i+1}
\to A/\mathfrak n^i\to0
$$
依次应用，从已完备的 $A/\mathfrak n$ 得到 $A/\mathfrak n^r=A$ 完备。

---

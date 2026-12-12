## 题面

设 F 是半自反局部凸空间，带有一个 R 上的代数结构，使得映射 $(u,v)\mapsto uv$（$F\times F$ 到 F 中的映射）对每个变量分别连续。设 m 是 T 上取值于 F 的测度，使得 $\mathbf{m}(fg)=\mathbf{m}(f)\mathbf{m}(g)$ 对 $\mathcal{K}(\mathrm{T})$ 中的 f 和 g 成立。试证：若数值函数 f,g 使 f、g 与 fg 都属于 $\mathcal{L}(\mathbf{m})$，则 $\int fg dm=(\int fd\mathbf{m})(\int gd\mathbf{m})$。（先处理 $g\in\mathcal{K}(\mathrm{T})$ 的情形，考虑两个测度 $f\mapsto\mathbf{m}(fg)$ 与 $f\mapsto\mathbf{m}(f)\mathbf{m}(g)$；然后类似地处理一般情形并利用习题 5。）$F=\mathcal{L}(\mathrm{G})$ 的情形，其中 G 自反，F 赋以逐点收敛拓扑或弱逐点收敛拓扑。

## 解答

先固定 $g\in\mathcal K(T)$。$g\cdot m$ 和 $\varphi\mapsto m(\varphi)m(g)$ 是向量测度，后者用右乘的连续性。它们在测试空间上相等，故对任意相应可积的 $f$，由命题 2 与习题 5 得 $m(fg)=m(f)m(g)$。现在固定一般 $f$，比较向量测度 $f\cdot m$ 与 $g\mapsto m(f)m(g)$；由刚证部分，它们在 $\mathcal K(T)$ 上相等。再用同一积分论证得所求。所有向量由半自反性落在 $F$。

若 $G$ 是自反赋范空间或自反局部凸空间，需使逐点有界算子族的闭包仍由连续算子组成；对自反 Banach（更一般桶式自反）空间，这由习题 2 给出。此时 $\mathcal L(G)$ 的逐点拓扑与弱逐点拓扑有相同的对偶和有界集，乘法对固定因子分别连续，结论给出算子积分乘法公式。题中自反空间按 TVS 的定义为桶式，故适用。

---

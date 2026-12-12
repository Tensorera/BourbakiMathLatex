## 题面

**第 9 题**

本习题旨在给出定理 2 的另一证明。设 G 是一个连通紧李群，T 是 G 的极大环面，N 是 T 的正规化子。记 $G \times^{N} T$ 为 $G \times T$ 按 N 的作用 $(g, t).n = (gn, n^{-1}tn)$ 得到的商流形（《微分流形与解析流形》，结果 6.5.1）。

**a)** 证明态射 $(g, t) \mapsto gtg^{-1}$ 从 $G \times T$ 到 G，通过取商定义出一个解析态射 $f : G \times^{N} T \to G$。

**b)** 设 $\theta$ 是 T 中一个元素，其幂集在 T 中稠密（《一般拓扑》，第 VII 章，§1，节 3，命题 7 的推论 2）。证明 $f^{-1}(\theta) = \{x\}$，其中 $x$ 是 $(e,\theta)$ 在 $\mathrm{G} \times^{\mathrm{N}}\mathrm{T}$ 中的类，并且 $f$ 在 $x$ 处无分歧。

**c)** 由习题 7 d) 得出 $f$ 是满射，并由此给出定理 2 的另一证明。

## 解答

a) 所给映射在 \((g,t)\mapsto(gn,n^{-1}tn)\) 下不变，故下降为解析映射。商可写成 \((G/T\times T)/(N/T)\)，是紧连通流形，维数等于 \(G\)。它可定向：\(G/T\) 取左不变定向（\(T\) 连通），\(T\) 取平移定向；右乘 \(n\) 在 \(G/T\) 的定向符号为 \(\operatorname{Ad}(n^{-1})\) 在 \(\mathfrak g/\mathfrak t\) 上的行列式符号，而在 \(T\) 上的因子为其在 \(\mathfrak t\) 上的符号。乘积是 \(\operatorname{Ad}(n^{-1})\) 在 \(\mathfrak g\) 上的符号，因 \(G\) 连通而为正。所以乘积定向下降到商。

b) 若 \(gtg^{-1}=\theta\)，环面 \(gTg^{-1}\) 含 \(\theta\) 的所有幂，因而含 \(T\)，且同维，必相同。故 \(g\in N\)，且 \((g,t)\) 等价于 \((e,\theta)\)。在该点，左平移下微分为
\[
(\mathfrak g/\mathfrak t)\oplus\mathfrak t\longrightarrow\mathfrak g,\qquad
(X,Y)\longmapsto (\operatorname{Ad}(\theta^{-1})-1)X+Y .
\]
因 \(\theta\) 的幂稠密，算子的固定 Lie 子空间是 \(Z_{\mathfrak g}(T)=\mathfrak t\)。取不变内积，第一项在其正交补上可逆，故微分可逆。

c) 映射从紧源出发，故真；由 a) 可选相对定向。b) 给出一个单点正则纤维，所以习题 7 d) 使 \(f\) 满射。即 \(G\) 每点都共轭到 \(T\)，正是定理 2。

---

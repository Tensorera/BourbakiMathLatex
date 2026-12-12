## 题面

**第 7 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $\mathfrak{a}$ 是半单李代数，$\mathfrak{h}$ 是 $\mathfrak{a}$ 的嘉当子代数，且 $\mathfrak{s}$ 是 $\mathfrak{a}$ 的一个包含 $\mathfrak{h}$ 的半单子代数。证明：

$$
(\mathfrak {a}, \mathfrak {h}) \text {is split} \Longleftrightarrow (\mathfrak {s}, \mathfrak {h}) \text {is split.}
$$

构造一个例子，其中 $\mathfrak{a}$ 可分裂但 $\mathfrak{s}$ 不可分裂。（取 $\mathfrak{a} = \mathfrak{sp}(4, k)$ 和 $\mathfrak{s} = \mathfrak{sl}(2, k')$，其中 $k'$ 是 $k$ 的二次扩域。）

## 解答

$\mathfrak h$ 在 $\mathfrak s$ 中仍为 Cartan（它在 $\mathfrak a$ 已自正规化），若在 $\mathfrak a$ 中分裂，自然在稳定子空间 $\mathfrak s$ 中也分裂。反向若 $\mathfrak s$ 相对于 $\mathfrak h$ 分裂，其简单余根基 $H_\alpha$ 张成 $\mathfrak h$。每个 $H_\alpha$ 属于一根 $\mathfrak{sl}_2$ 的标准三元组；令该三元组作用于有限维 $\mathfrak a$，由 §1 的表示定理 $H_\alpha$ 可对角化且特征值为整数。所有这些算子交换，便可在 $k$ 同时对角化。因此 $\mathfrak h$ 在 $\mathfrak a$ 分裂。

例取二次扩域 $k'/k$。在 $k'^2$ 上把标准交错型与 $\operatorname{Tr}_{k'/k}$ 复合，得四维 $k$ 向量空间上的非退化交错型。于是标量限制的 $\mathfrak{sl}_2(k')$ 嵌入分裂 $\mathfrak{sp}_4(k)$，自身却由 §2 习题 2(a) 不分裂。$k'\operatorname{diag}(1,-1)$ 是前者 Cartan，过到代数闭包，两嵌入分量给两独立辛对的对角算子，恰为后者二维 Cartan。由此也看出这里较大的代数虽可分裂，该共同 Cartan 并非其分裂 Cartan。

---

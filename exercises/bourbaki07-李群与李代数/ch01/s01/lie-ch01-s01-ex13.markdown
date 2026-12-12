## 题面

**第 13 题**

设 $\mathfrak{g}$ 为一个李代数，$\mathfrak{a}$ 和 $\mathfrak{b}$ 为 $\mathfrak{g}$ 的两个子模。对于每个整数 $i \geqslant 0$，如下定义子模 $\mathfrak{m}_i = \mathfrak{m}_i(\mathfrak{a},\mathfrak{b})$ 和 $\mathfrak{n}_i = \mathfrak{n}_i(\mathfrak{a},\mathfrak{b})$：$\mathfrak{m}_1 = \mathfrak{b}, \mathfrak{m}_{i+1} = [\mathfrak{m}_i,\mathfrak{b}], \mathfrak{n}_1 = \mathfrak{a}, \mathfrak{n}_{i+1} = [\mathfrak{n}_i,\mathfrak{b}]$。证明

$$
[ a, m _ {i} ] \subset n _ {i + 1}
$$

对于 $i = 1,2,\ldots$（对 $i$ 作归纳，注意到

$$
\mathfrak {m} _ {i} ([ a, b ], b) = \mathfrak {m} _ {i} (a, b)
$$

以及 $n_{i}([a,b],b)=n_{i+1}(a,b)$。

## 解答

对任意子模 $\mathfrak a,\mathfrak b$ 同时归纳。$i=1$ 是定义。Jacobi 恒等式及归纳假设给出
$$
[\mathfrak a,[\mathfrak m_i,\mathfrak b]]
 \subseteq [[\mathfrak a,\mathfrak m_i],\mathfrak b]
            +[[\mathfrak a,\mathfrak b],\mathfrak m_i].
$$
第一项包含于 $[\mathfrak n_{i+1},\mathfrak b]=\mathfrak n_{i+2}$。对第二项，用 $[\mathfrak a,\mathfrak b]$ 代替第一个子模应用第 $i$ 步，得到它包含于 $\mathfrak n_{i+1}([\mathfrak a,\mathfrak b],\mathfrak b)=\mathfrak n_{i+2}(\mathfrak a,\mathfrak b)$。

---

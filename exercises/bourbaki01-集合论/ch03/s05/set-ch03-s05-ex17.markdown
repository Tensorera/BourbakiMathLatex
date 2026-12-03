## 题面

让 $i, h, k$ 为三个整数，使得 $i \geqslant 1$ , $h \geqslant i$ , $k \geqslant i$ . 证明存在一个整数 $m_i(h, k)$ 且满足以下性质：对于每个至少含有 $m_i(h, k)$ 个元素的有限集 E，以及每个划分 $(\mathcal{X}, \mathcal{Y})$ （对集合 $\mathfrak{F}_i(\mathbf{E})$ （E 的 $i$ 元素子集所成的集合）的划分），不可能 E 的每个 $h$ 个元素的子集都包含一个子集 $\mathbf{X} \in \mathcal{X}$ ，且 E 的每个 $k$ 个元素的子集都包含一个子集 $\mathbf{Y} \in \mathcal{Y}$ ；换言之，若 E 的每个 $h$ 个元素的子集包含某个 $\mathbf{X} \in \mathcal{X}$ ，则存在 E 的一个具有 $k$ 个元素的子集 A，使得 A 的每个 $i$ 个元素的子集都属于 $\mathcal{X}$ 。（用归纳法证明。证明我们可以取

$$
m _ {1} (h, k) = h + k - 1, \quad m _ {i} (i, k) = k, \quad \text { 且 } \quad m _ {i} (h, i) = h,
$$

最后 $m_i(h, k) = m_{i-1}(m_i(h-1, k), m_i(h, k-1)) + 1$ 。如果 $E$ 是一个具有 $m_i(h, k)$ 个元素的集合，如果 $a \in E$ 并且如果 $E' = E - \{a\}$ ，证明，若该命题为假，则 $E'$ 的每个 $m_i(h-1, k)$ 个元素的子集都包含一个 $i-1$ 个元素的子集 $X'$ ，使得 $X' \cup \{a\} \in \mathcal{X}$ ，且 $E'$ 的每个 $m_i(h, k-1)$ 个元素的子集都包含一个 $i-1$ 个元素的子集 $Y'$ ，使得 $Y' \cup \{a\} \in \mathcal{Y}$ .

## 解答

---

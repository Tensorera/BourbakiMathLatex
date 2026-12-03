## 题面

令

$$
s _ {k} = \sum \mathrm{A} _ {m _ {1} \dots m _ {n}} p _ {1} ^ {m _ {1}} \dots p _ {n} ^ {m _ {n}},
$$

其中 $\mathbf{A}_{m_1\dots m_n}$ 是有理数，且求和遍及所有族 $(m_1,\dots,m_n)$ ，它们满足 $\sum i\cdot m_i = k$。证明 $\sum \mathbf{A}_{m_1\dots m_n} = 0$ 对 $k > 1$ 成立，且 $\sum |\mathbf{A}_{m_1\dots m_n}| = 1$ 对 $k\geqslant 1$ 成立。由此推出，在写出 $q_{j} = -p_{j}$ 后我们有

$$
(- 1) ^ {k} s _ {k} = \sum \left| \mathrm{A} _ {m _ {1} \dots m _ {n}} \right| q _ {1} ^ {m _ {1}} \dots q _ {n} ^ {m _ {n}}.
$$

## 解答

在初等对称函数的通常范围 $1\le k\le n$ 内，由形式对数可得

$$
\sum_{k\ge0}s_kT^k=\exp\left(\sum_{j\ge1}\frac{(-1)^{j-1}p_jT^j}{j}\right).
$$

所以权 $k$ 的指标族对应的系数为 $(-1)^{k-\sum m_j}\prod_j(j^{m_j}m_j!)^{-1}$。把所有 $p_j$ 置为 $1$ 后右边为 $\exp(\log(1+T))=1+T$，故 $k>1$ 时系数和为零。将各系数改为绝对值后，其生成函数是 $\exp(\sum_{j\ge1}T^j/j)=(1-T)^{-1}$，故任一正次数的系数和为 $1$。由于用 $q_j=-p_j$ 会使每项额外获得符号 $(-1)^{\sum m_j}$，乘上 $(-1)^k$ 后全成正号，得题给恒等式。

若要在有限元情形的 $k>n$ 使用此公式，需要区分形式幂和与有限元关系。题面只使用到 $p_n$，且此时 $s_k=0$，绝对值和的结论不能作为有限元公式延伸到 $k>n$。

---

## 题面

假设环 A 是局部诺特环；用 m 表示其极大理想。设 L 是由有限生成 A-模组成的复形，它在次数 &lt; 0 时为零，M 是一个有限生成的 A-模，且 q : L → M 是一个态射。我们作如下假设：

(i) 同态 $1 \otimes q : (\mathbf{A}/\mathfrak{m}) \otimes_{\mathbf{A}} \mathbf{L}_{0} \to (\mathbf{A}/\mathfrak{m}) \otimes_{\mathbf{A}} \mathbf{M}$ 是单射。

(ii) 我们有 $d_{i}(\mathbf{L}_{i})\subset \mathfrak{m}\mathbf{L}_{i - 1}$ 当 $i\geqslant 1$ ，并且映射

$$
\bar {d} _ {i}: \mathrm{L} _ {i} / \mathrm{mL} _ {i} \rightarrow \mathrm{mL} _ {i - 1} / \mathrm{m} ^ {2} \mathrm{L} _ {i - 1} \quad \text { is injective }.
$$

设 (P, p) 是 M 的一个投射分解， $u : L \to P$ 为一个态射，使得 $p \circ u = q$ 。证明 u 是单射，并且 $u(L)$ 是 P 作为分次 A-模的一个直和项（化归到分解 P 为极小的情形，并利用 VIII，§ 8，第 3 号，推论 3）。

## 解答

先证明一个局部环事实。设 $L$ 有限生成、$P$ 投射且 $v:L\to P$ 模 $\mathfrak m$ 后单射。把 $P$ 嵌入某自由模作为直和项。选 $L/\mathfrak m L$ 的基并提升到 $L$，这些提升由 Nakayama 引理生成 $L$。其在自由模中的像只用有限多个坐标，且在剩余除环上独立，可延拓成这有限自由模模 $\mathfrak m$ 后的一组基。任意提升给出的方阵在局部环上可逆，因为其模 Jacobson 根可逆。故原提升在自由模中生成一个自由直和项。由此 $v$ 单射，且把自由模的相应投影限制到 $P$ 可知 $v(L)$ 在 $P$ 中裂开。

由 (i) 和 $p u_0=q$，$u_0$ 模 $\mathfrak m$ 后单射，故上述事实适用。归纳设 $u_{i-1}$ 已裂开，则 $\mathfrak m L_{i-1}/\mathfrak m^2L_{i-1}\to\mathfrak m P_{i-1}/\mathfrak m^2P_{i-1}$ 单射。若 $u_i(x)\in\mathfrak m P_i$，还需检验其微分的二次过滤。将 $P$ 分解为极小分解与可缩投射直和项，用极小分解上的投影替换 $u$。这一分量的微分将 $\mathfrak mP_i$ 送入 $\mathfrak m^2P_{i-1}$，因为极小微分模 $\mathfrak m$ 为零。于是 $\bar d_i(\bar x)=0$，(ii) 使 $\bar x=0$。在极小分量内应用局部环事实，完成逐次归纳。原映射 $u$ 的极小分量已有逐次左逆，与投影合成就是 $u$ 的分次左逆。

---

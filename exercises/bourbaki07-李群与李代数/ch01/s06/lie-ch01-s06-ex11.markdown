## 题面

**第 11 题** ¶

第 6 节的约定除非另有说明均有效。

(a) 设 g 为李代数，r 为其根基，s 为 g 的 Levi 子代数，m 为包含 r 的 g 的理想。则存在 s 的理想 t，在 g 中是 m 的补，使得 $[m, t] \subset r$。

**(b)** 设 g 为李代数，a 为 g 的次不变子代数。则存在合成列 $g = g_{0} \supset g_{1} \supset \cdots \supset g_{k} = a$，使得 $g_{i}$ 是 $g_{i+1}$ 与一个子代数 $b_{i}$ 的直和，后者或者是 1 维且包含在 $r(g_{i})$（即 $g_{i}$ 的根基）中，或者是单的，且满足 $[b_{i}, g_{i+1}] \subset r(g_{i+1})$。（归结为 a 是 g 的理想的情形。设 $g' = g/a$，$r'$ 为 $g'$ 的根基。代数 $g'/r'$ 是它的单理想 $a_{1}, a_{2}, \ldots, a_{c}$ 的乘积。

取 $\mathfrak{g}'$ 的一个合成列，它由 $\mathbf{r}'$ 的逐次商均为 1 维的合成列以及理想 $a_1, a_1 \times a_2, \ldots, a_1 \times a_2 \times \cdots \times a_c$ 的原像组成。然后取该合成列在 $\mathfrak{g}$ 中的原像。）

## 解答

**(a)** $\mathfrak s\cap\mathfrak m$ 是半单代数 $\mathfrak s$ 的理想，选其直和余理想 $\mathfrak t$。因为 $\mathfrak r\subseteq\mathfrak m$ 且 $\mathfrak g=\mathfrak r+\mathfrak s$，有 $\mathfrak g=\mathfrak m\oplus\mathfrak t$。在商 $\mathfrak g/\mathfrak r\simeq\mathfrak s$ 中，$\mathfrak m$ 与 $\mathfrak t$ 的像是两个对易的理想，故 $[\mathfrak m,\mathfrak t]\subseteq\mathfrak r$。

**(b)** 沿任意次不变链分别细化即可，故先设 $\mathfrak a\triangleleft\mathfrak g$。在 $\mathfrak g/\mathfrak a$ 中，先按其半单商的简单因子逐个删去，直至到达根基；再对根基逐步取余维一理想直至为零，这可行因为非零可解代数的交换化非零。把链提升到 $\mathfrak g$。

上述任一满射将根基映到商的根基：根基的像可解，而除以此像是原半单商的一个商，仍半单。在细化链的可解段，相邻层的商一维，且上层根基满射到这一维商，因此取根基中一个提升所张成的直线为补子代数。在半单段，下层包含上层的根基，因此（a）给出简单补子，并保证括号在上层根基中。该括号也在下层，因为下层是理想；两者的交正是下层的根基（§5 第 10 题）。故得所求条件。

---

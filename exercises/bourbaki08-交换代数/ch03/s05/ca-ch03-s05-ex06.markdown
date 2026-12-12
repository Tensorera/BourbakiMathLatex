## 题面

**第 6 题**

设 A 是交换诺特环，$\mathfrak{I}$ 是 A 的一个理想，M 是一个 A-模。证明定理 1 的条件 (v) 等价于下述条件：

(v') 对于每个有限生成的 A-模 N 及 N 的每个子模 N'，典范映射 $(\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N}')^{\wedge} \to (\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N})^{\wedge}$ 是单射（其中两边分别是 M $\mathfrak{I}$ 和 M $\otimes_{A} N'$ 上的 $\otimes_{A} N$ -进拓扑所对应的 Hausdorff 完备化）。（证明 (v) 蕴含 (v') 时，仿照定理 1 的证明中部分 (E) 的论证。为看出 (v') 蕴含 (v)，考虑被 $\mathfrak{I}$ 的某个幂湮灭的 A-模 N。）

## 解答

假设 (v)，并设 $x$ 属于 (v′) 箭头的核。对固定 $k$，由 Artin–Rees 取 $n\ge k$ 使
$$
N'\cap\mathfrak I^n N\subseteq\mathfrak I^k N'.
$$
令 $M_n=M/\mathfrak I^n M$，则 $x$ 的第 $n$ 级分量在 $N'\otimes_A M_n$ 中，且映到 $N\otimes_A M_n$ 为零。由 (v) 的平坦性，$(N'/(N'\cap\mathfrak I^nN))\otimes_A M_n$ 单射至 $(N/\mathfrak I^n N)\otimes_A M_n$。故该分量来自 $(N'\cap\mathfrak I^nN)\otimes_A M_n$ 的像。以上包含使它下投到第 $k$ 级后为零。任意 $k$ 如此，故完备化中的 $x=0$。

反向取 $N=A/\mathfrak I^n$、$N'$ 为它的任意理想。两个张量积均被 $\mathfrak I^n$ 零化，所以它们已有分离离散拓扑，与自身的完备化相同。(v′) 给出该理想到正则模的包含与 $M_n$ 张量后单射。对商环的所有这些理想用平坦性判据，得 (v)。

---

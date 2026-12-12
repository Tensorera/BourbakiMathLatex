## 题面

**第 7 题**

设 g 是环 K 上的李 p-代数，满足 $pK = \{0\}$（p 为素数）。g 的导子 D 称为 p-导子，如果 $\mathrm{D}(x^{p}) = (\mathrm{ad} x)^{p-1}$。对所有 $x \in g$。每个内导子都是 p-导子。

**(a)** 若 $\mathbf{L}$ 是结合 K-代数，则 $\mathbf{L}$ 的每个导子都是 $p$-导子，当 $\mathbf{L}$ 被视为李 $p$-代数时。（使用第 1 节练习 19 的公式 (2)。）

**(b)** 设 g 有一组基。g 的导子为 p-导子的充要条件是它可延拓为 g 的限制包络代数的导子。推出，g 的 p-导子构成 g 的导子所成 p-代数的李 p-子代数。

**(c)** 若 D 是 $p$ -导子，作用于 $\mathfrak{g}$ ，则 D 的核是 $p$ -子代数。$\mathfrak{g}$ .

**(d)** 对于 g 的每个导子 D，$\mathrm{D}(x^{p}) - (\mathrm{ad} x)^{p-1}$ . $\bar{D}x$ 属于 g 的中心，对所有 $x \in g$（使用第 1 节练习 19 的公式 (2)，应用于 $\mathrm{L} = \mathcal{L}(\mathfrak{g})$）。

## 解答

题面的 $p$-导子条件完整写作 $D(x^{[p]})=(\operatorname{ad}x)^{p-1}Dx$。对内导子 $D=\operatorname{ad}a$，两边都等于 $-(\operatorname{ad}x)^pa$。

**(a)** 对结合代数导子，$D(x^p)=\sum_{j=0}^{p-1}x^j(Dx)x^{p-1-j}$。由第 1 节第 19 题，这正是所需的迭代伴随式。

**(b)** 李导子 $D$ 先延拓为 $U$ 的结合代数导子：在张量代数上按 Leibniz 法则延拓，李导子条件保证保持定义包络代数的关系理想。若 $D$ 是 $p$-导子，则由（a），所得延拓消去各 $x^p-x^{[p]}$，故下降至限制包络代数。反过来，若有这种延拓，对 $x^p=x^{[p]}$ 施导子，由（a）及上一题的单射性即得 $p$-导子条件。两个延拓的交换子仍是导子，特征 $p$ 下一个延拓的 $p$ 次幂也是导子，且这些运算与限制到 $\mathfrak g$ 可交换，故 $p$-导子构成限制李子代数。

**(c)** 导子核对括号封闭，而若 $Dx=0$，则 $D(x^{[p]})=(\operatorname{ad}x)^{p-1}Dx=0$。

**(d)** 对任一李导子 $D$ 有 $[D,\operatorname{ad}x]=\operatorname{ad}(Dx)$。$A\mapsto [D,A]$ 是 $\operatorname{End}_K(\mathfrak g)$ 的结合代数导子，因此由（a）
$$
\begin{aligned}
\operatorname{ad}(D(x^{[p]}))
&=[D,(\operatorname{ad}x)^p]\\
&=(\operatorname{ad}_{\operatorname{End}}\operatorname{ad}x)^{p-1}
       (\operatorname{ad}(Dx))
 =\operatorname{ad}((\operatorname{ad}x)^{p-1}Dx).
\end{aligned}
$$
两项之差因而在 $\mathfrak g$ 的中心。

---

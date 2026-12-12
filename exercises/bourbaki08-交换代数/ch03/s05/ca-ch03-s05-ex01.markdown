## 题面

**第 1 题**

令 A 为交换环，$\mathfrak{I}$ 为 A 的一个理想。称 A-模 M 关于 $\mathfrak{I}$ 是绝对 Hausdorff 的，是指对于每个有限生成的 A-模 N，A-模 N $\otimes_{\mathrm{A}}$ M 关于 $\mathfrak{I}$ -进拓扑都是 Hausdorff 的；绝对 Hausdorff 的 A-模称为理想 Hausdorff 模。

**(a)** M 关于 $\mathfrak{I}$ 是绝对 Hausdorff 的充要条件是：对于每个有限生成的 A-模 N 及 N 的每个子模 $\mathbf{N}'$，$\operatorname{Im}(\mathbf{N}' \otimes_{\mathbf{A}} \mathbf{M})$ 在 $\mathbf{N} \otimes_{\mathbf{A}} \mathbf{M}$ 的 $\mathfrak{I}$ -进拓扑下是闭的。

**(b)** 设 B 是交换的 A-代数，$\mathfrak{L}$ 是 B 的一个包含 $\mathfrak{I}B$ 的理想。如果 M 是关于 $\mathfrak{L}$ 绝对 Hausdorff 的 B-模，则 M 是关于 $\mathfrak{I}$ 绝对 Hausdorff 的 A-模。

## 解答

原文在两种概念之间给出蕴含：绝对 Hausdorff 必理想 Hausdorff，因为后者只需用有限生成理想作张量测试，前者用所有有限生成模。

**(a)** 对 $N'\subseteq N$，张量积右正合给出
$$
(N\otimes_A M)/\operatorname{Im}(N'\otimes_A M)\simeq(N/N')\otimes_A M .
$$
左侧的商拓扑就是右侧的 $\mathfrak I$-进拓扑，故像闭当且仅当该右侧分离。绝对 Hausdorff 时 $N/N'$ 有限生成，故此条件成立。反向取 $N'=0$，零子模闭即 $N\otimes_A M$ 分离。

**(b)** 对有限生成 $A$ 模 $N$，$B\otimes_A N$ 为有限生成 $B$ 模，且
$N\otimes_A M\simeq(B\otimes_A N)\otimes_BM$。右边 $\mathfrak L$-进分离，而 $\mathfrak I^n$ 所乘子模包含于 $\mathfrak L^n$ 所乘子模，故其 $\mathfrak I$-进滤过也分离。

---

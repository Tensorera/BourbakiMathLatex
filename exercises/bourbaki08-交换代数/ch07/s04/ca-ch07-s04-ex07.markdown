## 题面

**第 7 题**

设 A 为整闭 Noether 整环，E 为有限生成无扭 A-模，$\mathbf{E}^*$ 为其对偶模。

**(a)** 证明典范同态 $\mathbf{E}^{*}\otimes_{\mathbf{A}}\mathbf{E}\to \mathrm{End}_{\mathbf{A}}(\mathbf{E})$ 是伪同构。

**(b)** 由 (a) 推出：E 为投射 A-模的充分必要条件是 $E^{*} \otimes_{A} E$ 为自反 A-模。（注意，若 $E^{*} \otimes_{A} E$ 自反，则典范同态 $E^{*} \otimes_{A} E \to \operatorname{End}_{A}(E)$ 是双射。）

## 解答

**(a)** 自然映射把 $\varphi\otimes e$ 送到 $x\mapsto\varphi(x)e$。在每个高度一素理想处，$E_{\mathfrak p}$ 是有限自由模，且对偶与局部化交换，故此映射在该处是通常的矩阵单位同构。核、余核都是有限生成且在所有这些局部化为零，故是伪同构。

**(b)** 若 $E$ 投射，则 $E^*\otimes_A E$ 有限生成投射，故自反。反之假设张量模自反，则它无挠，(a) 的核为零。将两模识别为 $\operatorname{End}_K(E_K)$ 的子模，它们在所有高度一处相同。自反的源等于这些局部格的交，故包含靶，映射为同构。特别地恒等映射可写为有限和 $\operatorname{id}_E(x)=\sum_i\varphi_i(x)e_i$，这给出 $E$ 作为有限自由模的直和因子，因此投射。

---

## 题面

**第 1 题**

**(a)** 设 A 是绝对平坦环（第 I 章，§2，习题 17）。证明 Ass(A) 是 Spec(A) 的孤立点组成的集（注意 Ass(A) 是 A 的幂等元的零化子这样的素理想组成的集）。

**(b)** 由 (a) 推出一个环 A 的例子，使 $A \neq 0$ 且 $\operatorname{Ass}(A) = \varnothing$ （参见第 II 章，§4，习题 17），并且第 1 节命题 2 的推论 2 的结论对它不成立。

**(c)** 由 (b) 推出一个环 A 及 A 的乘性子集 S 的例子，使得 $p \mapsto S^{-1}p$ 这一从 $\text{Ass}(A) \cap \Phi$ 到 $\text{Ass}(S^{-1}A)$ 的映射（第 2 节，命题 5）不是满射。

## 解答

**(a)** 绝对平坦性给 $xA=eA$，其中 $e$ 幂等，故 $\operatorname{Ann}(x)=(1-e)A$。若此零化子为素，它是极大理想（绝对平坦环的所有素商为域），且
$$
V((1-e)A)=D(e)=\{\operatorname{Ann}(x)\}.
$$
故该点孤立。反之，若 $\{\mathfrak p\}$ 开，可取基本开集 $D(x)=\{\mathfrak p\}$。替换 $xA$ 为 $eA$，有 $V(\operatorname{Ann}x)=\{\mathfrak p\}$；而 $A/(1-e)A$ 仍绝对平坦，故约化，$\operatorname{Ann}x$ 为根理想，必等于 $\mathfrak p$。

**(b)** 令 $X=\{0,1\}^{\mathbb N}$，取 $A=C(X,\mathbb F_2)$（$\mathbb F_2$ 离散）。每个元素幂等，所以绝对平坦。其素理想是各点的求值核：一素理想决定哪些闭开集的特征函数不在其中，这些闭开集构成超滤子；由紧性有公共点，且闭开集分离点给出唯一性。基本开集由相应闭开集给出，故 $\operatorname{Spec} A\simeq X$。$X$ 无孤立点，因而 $\operatorname{Ass}(A)=\varnothing$。但 $A\ne0$，零倍乘不单射（也可取非平凡幂等元），所以去掉 Noether 条件后第 1 目命题 2 推论 2 失效。

**(c)** 在上述环任取点 $\mathfrak p$，令 $S=A\setminus\mathfrak p$。局部化是非零域，故伴随素理想集合为 $\{0\}$；原来的 $\operatorname{Ass} A$ 为空，映射不满射。

---

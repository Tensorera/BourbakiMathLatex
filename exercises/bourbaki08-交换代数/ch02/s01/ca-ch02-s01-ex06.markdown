## 题面

**第 6 题** ¶

(a) 设 A 是一个环，a、b 是 A 的两个理想且 b 有限生成；证明若商环 A/a 与 A/b 都是 Noether 环，则 A/ab 也是 Noether 环（注意 b/ab 是有限生成的 (A/a)-模）。

**(b)** 证明若环 A 的每个素理想都是有限生成的，则 A 是 Noether 环。（用反证法，证明在 A 的非有限生成理想所成的集合中将有一个极大元 c，而由假设它不是素的；于是将有两个理想 $a \supset c$ 、$b \supset c$ ，它们异于 c 且满足 $ab \subset c$ ；然后利用 (a)。）

## 解答

**(a)** $A/\mathfrak a\mathfrak b\to A/\mathfrak b$ 的核是 $\mathfrak b/\mathfrak a\mathfrak b$，它是有限生成 $A/\mathfrak a$-模，因此是 Noether $A$-模。商 $A/\mathfrak b$ 也是 Noether $A$-模。Noether 模在扩张下封闭，故 $A/\mathfrak a\mathfrak b$ 为 Noether 环。

**(b)** 若存在非有限生成理想，则这些理想的任一非空链的并仍非有限生成：若并由有限多个元素生成，这些元素全部在链的某一项中，使并等于该项。由 Zorn 引理取极大非有限生成理想 $\mathfrak c$。它是真理想且由假设不是素理想，故可取严格包含 $\mathfrak c$ 的 $\mathfrak a,\mathfrak b$ 使 $\mathfrak a\mathfrak b\subseteq\mathfrak c$，如 (a) 所用的加上一对乘积落在 $\mathfrak c$ 的元素。$\mathfrak a,\mathfrak b$ 及所有含它们的理想都有限生成，故 $A/\mathfrak a,A/\mathfrak b$ Noether，并且 $\mathfrak a\mathfrak b$ 有限生成。由 (a)，$A/\mathfrak a\mathfrak b$ Noether，所以其理想 $\mathfrak c/\mathfrak a\mathfrak b$ 有限生成。将在商中的生成元提升，再加入 $\mathfrak a\mathfrak b$ 的有限生成元，就得到 $\mathfrak c$ 的有限生成，矛盾。

---

## 题面

**第 6 题**

**a)** 设 A 是一个环，M 是忠实的诺特 A-模。证明 A 是诺特环。

**b)** 设 A 是一个环，M 是忠实的有限生成 A-模。假设对于 A 的每个理想的递增序列 $(\mathfrak{a}_{i})_{i\in\mathbb{N}}$，M 的子模序列 $(\mathfrak{a}_{i}\mathbf{M})_{i\in\mathbb{N}}$ 是稳定的。则 A 是诺特环。（根据 (a)，只需证明 M 是诺特 A-模。将情形化归到：对于 A 的每个非零理想 a，A-模 M/aM 是诺特的；并且对于 M 的每个非零子模 N，A-模 M/N 不是忠实的。）

**c)** 设 B 是一个诺特环，A 是 B 的子环，且 B 是有限 A-代数。则 A 是诺特环。（这使得可以在 § 4 第 1 号的命题 2 中去掉 A 是诺特环的假设。）

## 解答

**a)** Noether 模有限生成。取 $M$ 的生成元 $m_1,\ldots,m_r$，则 $a\mapsto(am_1,\ldots,am_r)$ 是 $A\hookrightarrow M^r$ 的单射，因为 $M$ 忠实。因此 $A$ 作为模 Noether。

**b)** 假设 $M$ 不是 Noether 模。由题设的升链条件，可在所有使 $M/\mathfrak aM$ 非 Noether 的子模 $\mathfrak aM$ 中取一个极大者。换成该商，同时把环商掉其零化子，可假定 $M$ 仍忠实且非 Noether，而对任何非零理想 $\mathfrak b$，$M/\mathfrak bM$ 为 Noether 模。

再在使 $M/N$ 忠实的子模 $N$ 中取极大者。这样的子模链的并仍满足条件，因为若 $aM$ 包含于并，则 $aM$ 有限生成，已包含在链的某一项中，于是 $a=0$。故可用 Zorn 引理。商 $M/N$ 仍非 Noether，否则 a) 使 $A$ Noether，迫使原 $M$ Noether。替换为此商后，对非零理想 $\mathfrak b$ 的上述性质仍成立。现在每个非零子模 $N'$ 都使 $M/N'$ 不忠实，故存在 $a\ne0$ 满足 $aM\subset N'$，于是 $M/N'$ 是 Noether 模。任何子模升链从首个非零项之后可在其 Noether 商模中检验，必稳定。这与假设矛盾。

**c)** 对忠实有限 $A$-模 $M=B$，所有 $\mathfrak aB$ 都是 $B$ 的理想，故其升链稳定。由 b) 得 $A$ Noether。

---

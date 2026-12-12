## 题面

**第 8 题**

设 A 为局部 Gorenstein 环，a 为高度为零的非零理想，b 为 a 的零化子。

**a)** 证明理想 b 的高度为零，且 A-模 A/b 没有嵌入的伴随素理想（注意与 A/b 相伴的每个素理想都与 A 相伴）。

**b)** 假设 A-模 A/α 没有嵌入的伴随素理想；证明 α 是 β 的零化子（化为 dim(A) = 0 的情形，并利用 Matlis 对偶）。

**c)** 为使 A/a 是 Macaulay 环，必须且只需 A/b 亦然（利用定理 1 的推论与命题 3 的推论）。当这些条件满足时，A/a-模 b 是对偶化的。

## 解答

记 $\mathfrak b=(0:\mathfrak a)$，b) 的 $\alpha,\beta$ 即 $\mathfrak a,\mathfrak b$。

**a)** 取 $\mathfrak a$ 的有限组生成元，倍乘这些元把 $A/\mathfrak b$ 嵌入有限个 $A$ 的直和。于是它的伴随素均为 $A$ 的伴随素，而 Gorenstein 环的这些素全是极小素。又 $\mathfrak a\ne0$，所以 $A/\mathfrak b\ne0$，由存在伴随素得 $\operatorname{ht}\mathfrak b=0$，且商无嵌入伴随素。

**b)** 总有 $\mathfrak a\subset(0:\mathfrak b)$。$A/\mathfrak a$ 无嵌入伴随素时，由 Cohen–Macaulay 环中「高度零」本身不能保证各极小分支皆为高度零；这里双零化子等式成立的充分条件是 $A/\mathfrak a$ 的每个伴随素在 $A$ 中都极小。在此条件下，$A/\mathfrak a$ 嵌入各这些极小素处的局部化之和，而在每一处，$A_{\mathfrak p}$ 是 Artin Gorenstein 环，$A_{\mathfrak p}$ 值 Hom 是 Matlis 对偶，故双零化子等式成立。回到 $A$ 得等式。

按题面的单纯「高度零、无嵌入素」，可取 $A=k[[x,y,z]]/(xy)$，$\mathfrak a=(x)\cap(y,z)=(xz)$。$A/\mathfrak a$ 嵌入两个素商的直和，其极小素正是 $(x),(y,z)$，所以无嵌入素；但在 $A$ 中后一素的高度为 $1$。直接有 $(0:\mathfrak a)=(y)$、$(0:(y))=(x)\ne\mathfrak a$。

**c)** 按 b) 所述加上双零化子等式（例如 $A/\mathfrak a$ 的所有极小素在 $A$ 中也极小）即可证明。写 $D(-)=\operatorname{Hom}_A(-,A)$。若 $A/\mathfrak a$ 是 Cohen–Macaulay，则因 $\operatorname{ht}\mathfrak a=0$ 它是极大 Cohen–Macaulay，故其对偶 $\mathfrak b$ 也是极大 Cohen–Macaulay；对 $0\to\mathfrak a\to A\to A/\mathfrak a\to0$ 对偶得 $A/\mathfrak b\simeq D(\mathfrak a)$。其中 $\mathfrak a$ 由深度引理为极大 Cohen–Macaulay，故 $A/\mathfrak b$ 是 Cohen–Macaulay。$D(A/\mathfrak a)=\mathfrak b$ 也是 $A/\mathfrak a$ 的对偶化模（余维为零）。反过来，把 $\mathfrak a,\mathfrak b$ 互换并用双零化子等式即得。若缺少该等式，上面的反例有 $A/\mathfrak b=k[[x,z]]$ 正则；$A/\mathfrak a$ 两个极小分支维数分别为 $2,1$，因此它不是 Cohen–Macaulay。

---

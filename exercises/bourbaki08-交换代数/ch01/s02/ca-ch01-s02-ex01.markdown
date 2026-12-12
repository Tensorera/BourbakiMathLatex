## 题面

**第 1 题**

给出左 A-模的正合序列 $0 \rightarrow N' \rightarrow N \rightarrow N'' \rightarrow 0$ 与右 A-模 E 的一个例子，使 E 是 $N'$ -平坦与 $N''$ -平坦的，但不是 N-平坦的（例如取 $N' = N'' = Z/2Z$ ）。

## 解答

取 $A=\mathbb Z$、$E=\mathbb Z/2$，用正合列
$$
0\longrightarrow\mathbb Z/2\xrightarrow{\bar1\mapsto\bar2}\mathbb Z/4
\longrightarrow\mathbb Z/2\longrightarrow0 .
$$
两端的模只有自身和零两个子模，所以 $E$ 对它们相对平坦。但把首箭头与 $E$ 张量，得到 $\mathbb Z/2\to\mathbb Z/2$ 的零映射，故 $E$ 对中项不相对平坦。

---

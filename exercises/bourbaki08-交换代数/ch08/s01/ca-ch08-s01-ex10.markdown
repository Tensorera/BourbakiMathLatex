## 题面

**第 10 题**

如果 Spec(A) 的所有不可约分支都具有相同维数，则称环 A 为等维的。令 A 为环，n 为整数。以下条件等价：

**a)** A 的每条素理想链都包含于一条长度为 n 的链中；

**b)** 对 A 的每个极大理想 m，环 A $_{m}$ 都是等维的、串联的，且维数为 n。

## 解答

**a) ⇒ b)** 先有所有链长 $\le n$，故任一链可依次补成饱和链。固定极大理想 $\mathfrak m$。若 $\mathfrak p$ 为 $\mathfrak m$ 下的极小素理想，则一条从 $\mathfrak p$ 到 $\mathfrak m$ 的饱和链在全谱中也不能再扩充，故长度为 $n$。这给出 $A_{\mathfrak m}$ 维数 $n$，且每个不可约分支（对应一个这样的 $\mathfrak p$）都有维数 $n$。验证串联性时，在给定两端 $\mathfrak q\subset\mathfrak r\subseteq\mathfrak m$ 的任一饱和链下面和上面，补上固定的两条饱和链，分别通到一个极小素理想和 $\mathfrak m$。每次所得完整链都有长度 $n$，故中间部分长度相同。

**b) ⇒ a)** 将给定链放到其末素理想上方的一个极大理想 $\mathfrak m$ 中，视作 $A_{\mathfrak m}$ 的链。选其首素理想之下的极小素理想 $\mathfrak p$，然后补成 $\mathfrak p$ 到 $\mathfrak m$ 的饱和链；有限维保证补足只需有限步。等维性给出 $\dim(A_{\mathfrak m}/\mathfrak p A_{\mathfrak m})=n$，故有长度 $n$ 的此类链。串联性使所有同端点饱和链皆长度 $n$。收缩到 $A$ 即得。

---

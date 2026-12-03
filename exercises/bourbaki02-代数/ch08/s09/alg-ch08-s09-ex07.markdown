## 题面

¶ 设 A 是一个环，I 是这样的序数 $\alpha$ 所成之集：$\text{Card}(\alpha) \leqslant \text{Card}(A)$（《集合论》，III, §6, 第 241 页，习题 10）。用超限归纳定义双边理想 $\mathfrak{N}_{\alpha}$（对每个 $\alpha \in I$）如下。取 $\mathfrak{N}_0 = \mathfrak{N}$（习题 6, b)）。若 $\alpha$ 有后继 $\alpha + 1$，则 $\mathfrak{N}_{\alpha+1}$ 是使 $\mathfrak{N}_{\alpha+1}/\mathfrak{N}_{\alpha}$ 为 $A/\mathfrak{N}_{\alpha}$ 的诸幂零双边理想之和的双边理想。若 $\alpha$ 是一个极限序数，则取 $\mathfrak{N}_{\alpha}$ 为诸 $N_{\beta}$（$\beta < \alpha$）的并。设 $\tau$ 是使 $N_{\tau+1} = N_{\tau}$ 的最小序数；理想 $P = N_{\tau}$ 称为 A 的素根。

a) 证明我们有 $N \subset P \subset G$，且 P 是 A 的最小半素诣零理想。$^{(1)}$

b) 证明 $\mathfrak{P}$ 是 A 的诸半素双边理想的交（参见 VIII, 第 149 页，习题 3）。

c) 证明 P 是 A 的诸素双边理想的交（同前所引，c)）。d) 证明 P 是 A 中具有下述性质的元素 a 所成之集：A 中元素的每个序列 $(a_{n})_{n\geqslant0}$，若它满足 $a_{0}=a$ 且对每个 n 有 $a_{n+1}\in a_{n}Aa_{n}$，则它具有有限支集（方法同同前所引）。

## 解答

递归在 $|A|$ 的后继基数之前必稳定，否则可从每一次严格上升选取一个此前未出现的元素，所得不同元素数超过 $|A|$。

**a)** 超限归纳证明每个 $\mathfrak N_\alpha$ 都诣零。后继步利用“商的各元素幂零，且底理想的各元素幂零”推出原理想中各元素幂零；极限步用并中每个元素已属于某一层。故 $\mathfrak N\subset\mathfrak P\subset\mathfrak G$。稳定性说明 $A/\mathfrak P$ 无非零幂零双边理想，故 $\mathfrak P$ 半素。任一半素理想 $I$ 都含 $\mathfrak N_0$。若它含 $\mathfrak N_\alpha$，则由 $A/\mathfrak N_\alpha\to A/I$，每个幂零双边理想的像为零，所以含 $\mathfrak N_{\alpha+1}$；极限也成立。故 $\mathfrak P\subset I$，给出最小性。

**b)** 上述论证表明 $\mathfrak P$ 本身半素且包含于每个半素理想，即为这些理想之交。

**c)** 由 §8 习题 3，每个半素理想是它上方的素理想之交，故 b) 即给出所求。

**d)** 若序列从 $a$ 开始且始终非零，对集合 $\{a_n\}$ 取一个避开它的极大双边理想 $\mathfrak p$。它是素理想：若 $I,J$ 都不包含于 $\mathfrak p$，则 $\mathfrak p+I$ 和 $\mathfrak p+J$ 各含某个 $a_n$，继而含同一个较后项 $a_m$。于是 $a_{m+1}$ 在它们的乘积内，迫使 $IJ\not\subset\mathfrak p$。故 $a\notin\mathfrak P$。反过来，若 $a\notin\mathfrak P$，由 c) 取一个不含 $a$ 的素理想。若 $a_n$ 不在其中，由素性可选 $a_{n+1}\in a_n A a_n$ 仍不在其中。这给出全非零序列。任意这样的序列一旦某项为零以后全零，故所求判据成立。

---

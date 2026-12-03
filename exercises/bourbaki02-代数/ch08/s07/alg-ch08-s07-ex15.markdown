## 题面

设 A 是一个环。若对 A 的任意双边理想 a 与 b，关系 $ab \subset p$ 蕴含 $a \subset p$ 或 $b \subset p$，则称 A 的双边理想 p 为素理想。

a) 证明当 A 交换时，这个定义与 I, §9, No. 3, 第 117 页给出的定义一致。

b) 一个双边理想 $\mathfrak{p}$（$A$ 的）是素的，当且仅当对所有元素 $a$ 与 $b$（$A - \mathfrak{p}$ 的），存在 $x \in A$，使得 $axb \notin \mathfrak{p}$。

## 解答

素理想按通常定义须是真理想；若不排除 $\mathfrak p=A$，两种题面所述判据都对它空真。

**a)** 若交换环中 $\mathfrak p$ 满足理想乘积判据，对主理想 $(a),(b)$ 应用，便得 $ab\in\mathfrak p$ 蕴含 $a$ 或 $b$ 在 $\mathfrak p$ 中。反过来，若两理想均不包含于 $\mathfrak p$，各取一个不在其中的元素，二者的积也不在，遂得理想判据。

**b)** 若对 $a,b\notin\mathfrak p$ 有 $aAb\subset\mathfrak p$，则双边理想 $(AaA)(AbA)$ 包含于 $\mathfrak p$，但两因子均不包含于它，违反素性。反向，若 $I,J$ 均不包含于 $\mathfrak p$，取 $a\in I\setminus\mathfrak p,b\in J\setminus\mathfrak p$，题设给出 $axb\in IJ\setminus\mathfrak p$，故得素性。

---

## 题面

**第 2 题**

设 M、N 是 A-模 E 的两个子模，且 $M + N$ 是平坦的。为使 M 与 N 都平坦，必须且只需 $M \cap N$ 是平坦的。

## 解答

有正合列
$$
0\longrightarrow M\cap N\xrightarrow{x\mapsto(x,-x)}
M\oplus N\xrightarrow{(x,y)\mapsto x+y}M+N\longrightarrow0 .
$$
与任意反侧模 $L$ 的 Tor 长正合列中，商 $M+N$ 的正次数 Tor 全为零，故 $\operatorname{Tor}_1(L,M\cap N)\simeq\operatorname{Tor}_1(L,M\oplus N)$（若所给是右模则交换 Tor 的两个位置）。因此交平坦等价于直和平坦，后者等价于 $M,N$ 各自平坦。

---

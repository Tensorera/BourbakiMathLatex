## 题面

证明：

$$
n. \inf (x, y) + \inf (n x, n y) = 2 n. \inf (x, y)
$$

在半格序幺半群中（参见习题 8）。由此推出 $\inf(nx, ny) = n \cdot \inf(x, y)$ ，如果 $\inf(x, y)$ 是正则元。

## 解答

令 $a=x\wedge y$。由平移保持下确界，展开得 $na=\bigwedge_{0\le k\le n}(kx+(n-k)y)$。再与 $nx\wedge ny$ 相加，所得两组项分别对应系数 $k+n$ 和 $k$，其并恰覆盖 $0,\ldots,2n$。因此
$$
na+(nx\wedge ny)=\bigwedge_{0\le j\le 2n}(jx+(2n-j)y)=2na.
$$
若 $a$ 正则（可消去），则 $na$ 也正则，消去便得到 $nx\wedge ny=na$。

---

## 题面

**第 4 题**

**(a)** 假设 2 在 K 中可逆。设 $\mathfrak{a}$ 是 K 上的李代数。在 K-模 $\mathfrak{a}' = \mathfrak{a} \times \mathfrak{a}$ 上按下式定义括号运算：

$$
[ (x _ {1}, x _ {2}), (y _ {1}, y _ {2}) ] = ([ x _ {1}, y _ {1} ] + [ x _ {2}, y _ {2} ], [ x _ {1}, y _ {2} ] + [ x _ {2}, y _ {1} ]).
$$

于是 $\mathfrak{a}'$ 是李 K-代数，而映射 $x\mapsto \frac{1}{2} (x,x)$、$x\mapsto \frac{1}{2} (x, - x)$ 是把 $\mathfrak{a}$ 同构到理想 $\mathfrak{b}$ 和 $\mathfrak{c}$ 的同构；这些理想是 $\mathfrak{a}'$ 的理想，且 $\mathfrak{a}'$ 是它们的直和。（考虑 $\mathrm{K}'$，它是 $\mathbf{K}$ 的二次扩域，以 1 和 $k$ 为基，且 $k^2 = 1$。构造 $\mathfrak{a}_{(\mathrm{K}',1)}$，然后把标量环限制为 $\mathbf{K}$。注意，$\frac{1}{2} (1 + k)$ 和 $\frac{1}{2}(1 - k)$ 是 $\mathrm{K}'$ 的幂等元，并且 $(1 + k)(1 - k) = 0$。）

**(b)** 设 $a$ 是实李代数，$\mathfrak{g} = a_{(C)}$，而 $b$ 是把 $\mathfrak{g}$ 的标量域限制为 $\mathbf{R}$ 后得到的实李代数。证明 $b_{(C)}$ 同构于 $a_{(C)}'$，其中 $a'$ 是（a）中引入的代数。（考虑 $\mathrm{V} = \mathbf{C} \otimes_{\mathbf{R}} \mathbf{C}$，把它作为 $\mathbf{C}$ 上的向量空间，并规定标量乘法为 $(z \otimes z')z'' = z \otimes z'z''$。注意，$\mathrm{V}$ 是实向量子空间 $\mathrm{V}$ 的复化，其中该子空间由 $1 \otimes 1$ 和 $i \otimes i$ 生成；该子空间可识别为 $\mathbf{R}$ 的二次扩域，其基为 1 和 $k$，且 $k^2 = 1$。）

## 解答

**(a)** 取二阶 $K$-代数 $R=K[t]/(t^2-1)$。括号 $[x\otimes r,y\otimes s]=[x,y]\otimes rs$ 在 $\mathfrak a\otimes_K R$ 上定义李代数，把 $(x_1,x_2)$ 对应于 $x_1\otimes1+x_2\otimes t$ 即得题设括号。题中的扩张是秩二的代数扩张。$e_\pm=(1\pm t)/2$ 是和为 $1$ 的正交幂等元，$R=Ke_+\oplus Ke_-$。因此 $\mathfrak a\otimes R$ 是两个相互对易的理想的直和，映射 $x\mapsto x\otimes e_\pm$ 就是所求同构。

**(b)** 有复李代数同构
$$
\mathfrak b_{\mathbb C}\cong\mathfrak a\otimes_{\mathbb R}
     (\mathbb C\otimes_{\mathbb R}\mathbb C),
$$
其中复标量作用于最后一个因子。令 $k=i\otimes i$，则 $k^2=1$，且 $1\otimes1,k$ 构成该系数代数的复基。故它同构于 $\mathbb C[t]/(t^2-1)$；对 $\mathfrak a_{\mathbb C}$ 应用（a）的第一步便得到 $(\mathfrak a_{\mathbb C})'$。

---

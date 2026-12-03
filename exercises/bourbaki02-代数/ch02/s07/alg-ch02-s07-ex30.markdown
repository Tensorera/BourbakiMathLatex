## 题面

¶ 设 A 是一个整环，E 和 F 是两个 A-模。证明若 x 是 E 的自由元素而 y 是 F 的自由元素，则 $x \otimes y \neq 0$ （在 $E \otimes_{A} F$ 中）。（先将其归结为 E 和 F 都无挠的情形，再归结为 E 和 F 都有限生成的情形，并利用习题 29 (b) 证明存在 $E \times F$ 到 K 的一个 A-双线性映射 f，使得 $f(x, y) \neq 0$ 。）

## 解答

令 $K$ 为 $A$ 的分式域。因为 $x,y$ 自由，局部化的核是挠子模这一事实说明 $\overline x=1\otimes x\in E_{(K)}$、$\overline y=1\otimes y\in F_{(K)}$ 都非零。在两个 $K$-向量空间中分别把这两个非零向量扩成基，据此选线性形式 $f,g$ 满足 $f(\overline x)=g(\overline y)=1$。映射
$$
E\times F\longrightarrow K,\qquad (e,f_0)\longmapsto f(1\otimes e)\,g(1\otimes f_0)
$$
是 $A$-双线性，故诱导 $E\otimes_A F\to K$。它把 $x\otimes y$ 送到 $1$，所以该张量非零。

---

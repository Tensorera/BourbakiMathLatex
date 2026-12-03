## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换 Banach 代数。下列条件等价：

**(i)** A 无根，且 $\mathcal{G}(\mathrm{A})$ 在 $\mathcal{C}_0(\mathsf{X}(\mathrm{A}))$ 中是闭的；

**(ii)** $\mathcal{G}$ 是 A 到 $\mathcal{G}(\mathrm{A})$ 上的一个同胚；

**(iii)** 存在常数 c > 0，使得对一切 $\|x\|^{2} \leqslant c\|x^{2}\|$ 有 $x \in A$。

## 解答

(i) 使连续 Gelfand 变换成为到闭 Banach 子空间的双射，由开映射定理得 (ii)。若 (ii)，其逆有界，故有 $\|x\|\le C\|\mathcal Gx\|_\infty=C\rho(x)$，进而 $\|x\|^2\le C^2\rho(x^2)\le C^2\|x^2\|$，得到 (iii)。若 (iii)，反复迭代并取 $2^j$ 次根，得 $\|x\|\le c\rho(x)=c\|\mathcal Gx\|_\infty$。于是 Gelfand 变换单射且逆在像上有界；Banach 完备性再给像闭，即 (i)。

---

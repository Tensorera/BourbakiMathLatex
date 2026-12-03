## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

用 $\Omega$ 表示 $(z_1, z_2) \in \mathbf{C}^2$ 中满足 $|z_1| \leqslant 1$、$|z_2| \leqslant 1$ 的元素所成的集合。设 $\alpha \in [0,1]$，并用 $\Omega_\alpha$ 表示 $(z_1, z_2) \in \mathbf{C}^2$ 中满足

$$
| z _ {1} | \leqslant 1, \quad | z _ {2} | \leqslant (1 - \alpha) | z _ {1} | + \alpha .
$$

**a)** $\Omega$ 与 $\Omega_{\alpha}$ 在 $\mathbf{C}^2$ 中的余集是连通的。

**b)** $\Omega$ 是 $\Omega_{\alpha}$ 的多项式凸包。（若 $(z_1^0, z_2^0) \in \Omega$ 且 $\mathrm{P} \in \mathbf{C}[z_1, z_2]$，则存在 $z \in \mathbf{C}$ 使 $|z| = 1$ 且 $|\mathrm{P}(z_1^0, z_2^0)| \leqslant |\mathrm{P}(z, z_2^0)|$；而 $|\mathrm{P}(z, z_2^0)| \leqslant \sup_{(z_1, z_2) \in \Omega_{\alpha}} |\mathrm{P}(z_1, z_2)|$。）

## 解答

a) 若一点在任一所列集合外，则将两坐标同时乘 $t\ge1$ 仍在其外：若 $|z_1|>1$ 直接，若 $|z_2|>(1-\alpha)|z_1|+\alpha$，放大保留严格不等式。这给通到一个大球的外部的路径；该外部连通，故原余集路径连通。

b) 固定 $z_2^0$ 在单位盘，对 $z_1$ 用最大模原理，$|z_1|=1$ 处整个第二坐标单位盘都落在 $\Omega_\alpha$，故 $\Omega$ 包含在其多项式凸包中。反向两坐标多项式的上界为 1，迫使凸包包含于 $\Omega$。

---

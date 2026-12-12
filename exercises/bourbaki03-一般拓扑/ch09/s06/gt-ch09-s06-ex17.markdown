## 题面

a) 设 $\mathbf{X}, \mathbf{X}'$ 是两个可度量化空间，其中 $\mathbf{X}'$ 是可数型的，且设 $(\mathbf{U}_n')$ 是 $\mathbf{X}'$ 的拓扑的可数基。设 $\alpha$ 是可数的偶（相应地，奇）序数。若映射 $f: \mathbf{X} \to \mathbf{X}'$ 使 $f^{-1}(\mathbf{U}_n')$ 属于 $\mathfrak{G}_{\alpha}(\mathbf{X})$[相应地 $\mathfrak{F}_{\alpha}(\mathbf{X})$]（对每个 $n$），则 $f$ 是类 $\alpha$ 的波莱尔映射。

b) 设 $(\mathbf{X}_{n}^{\prime})$ 是可数型的可度量化空间的序列。映射 $f = (f_{n}) : \mathbf{X} \to \prod_{n} \mathbf{X}_{n}^{\prime}$ 是类 $\alpha$ 的，当且仅当每个 $f_{n}$ 都是类 $\alpha$ 的[利用 a)]。由此推出：若 X 是可数型的，则 X 上类 $\alpha$ 的有限实值函数组成一个环。

c) 设 X, X' 是两个可数型的可度量化空间，且 $\alpha$ 是可数的偶（相应地，奇）序数。若映射 $f: X \to X'$ 是类 $\alpha$ 的，试证其图像属于 $\mathfrak{F}_{\alpha}(X \times X')$[相应地 $\mathfrak{G}_{\alpha}(X \times X')$][利用 b) 与习题 16 b)]。

## 解答

沿用习题 16 的 $\mathcal S_\alpha$ 为开逆像类、$\mathcal P_\alpha$ 为闭逆像类。

**a)** 每个开集是给定可数开基的某可数子族的并，逆像仍是诸基逆像的并。$\mathcal S_\alpha$ 对可数并封闭，所以所有开逆像都在 $\mathcal S_\alpha$。取补便得到所需闭逆像条件，故为类 $\alpha$。

**b)** 若 $f$ 是类 $\alpha$，每个 $f_n$ 的开集逆像等于 $f$ 对某个开柱集的逆像，因而也为类 $\alpha$。反过来，乘积有由有限个基坐标条件构成的可数基，每个基集的逆像是有限个相应开集逆像的交，仍在 $\mathcal S_\alpha$。应用 a) 得 $f$ 是类 $\alpha$。若两个有限实值函数为类 $\alpha$，其有序对亦然，复合连续的加法或乘法运算不提高类（可直接检验闭集逆像）。取负同理，常函数为连续，故这些函数组成环。此环结论不需要对定义域另加可数型假设。

**c)** 映射 $(x,y)\mapsto(f(x),y)$ 是类 $\alpha$，因为其第一坐标是 $f$ 与连续投影的复合，第二坐标连续，再用 b)。图像正是目标 $X'\times X'$ 的闭对角线的逆像，故在 $\mathcal P_\alpha(X\times X')$ 中，即为所述奇偶对应的类别。

---

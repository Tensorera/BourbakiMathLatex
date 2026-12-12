## 题面

证明公理 $(\mathrm{O}_{\mathrm{III}})$ 与下列每条公理等价：

$(\mathrm{O}_{\mathrm{III}}^{\prime\prime})$ 若 F 是 X 的任一闭子集，则 F 的所有闭邻域之交等于 F。

$(\mathrm{O}_{\mathrm{III}}^{\prime\prime})$ 若 F 是 X 上收敛于点 a 的任一滤子，则以 F 中诸集的闭包为基的 X 上的滤子 F 也收敛于 a。

## 解答

把 $(O_{III})$ 写成：每个点的任一邻域都包含该点的一个闭邻域。

对闭集 $F$ 及 $x\notin F$，取 $x$ 的闭邻域 $K\subset X\setminus F$。$X\setminus\operatorname{int}K$ 是 $F$ 的闭邻域且不含 $x$。因此所有这类闭邻域之交为 $F$。反过来对 $a$ 的开邻域 $U$，应用交性质于 $F=X\setminus U$，取不含 $a$ 的闭邻域 $N$。闭集 $X\setminus\operatorname{int}N$ 含开邻域 $X\setminus N$ 且包含于 $U$，给 $(O_{III})$。

若滤子 $\mathfrak F$ 收敛于 $a$，则每个闭邻域 $K$ 都在 $\mathfrak F$ 中，并在取闭包所生滤子中，因为 $\overline K=K$。由闭邻域基条件，新滤子也收敛。反过来把此结论施于 $a$ 的邻域滤子，任一邻域必须包含某个原邻域的闭包（这些闭包向下有向，组成基），这就是 $(O_{III})$。

---

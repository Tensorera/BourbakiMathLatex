## 题面

a) 证明满足公理 (O $_{III}$ ) 的每个 Kolmogoroff 空间都是豪斯多夫的（从而是正则的）。

b) 在一个三元集上构造一个满足公理 $(\mathrm{O}_{\mathrm{III}})$ 的非豪斯多夫拓扑。

## 解答

**(a)** 对异点 $x,y$，由 $T_0$ 可取一个含其中一点 $x$ 而不含另一点 $y$ 的开集 $U$（必要时交换）。用 $(O_{III})$ 取闭邻域 $K$，$x\in\operatorname{int}K\subset K\subset U$。则 $\operatorname{int}K$ 与 $X\setminus K$ 分离两点，故 Hausdorff。带 $(O_{III})$ 的 Hausdorff 空间即正则。

**(b)** 在 $\{0,1,2\}$ 上取由分块 $\{0,1\},\{2\}$ 所生成的拓扑。所有开集亦闭，满足 $(O_{III})$，但 $0,1$ 的所有邻域相同，故非 Hausdorff。

---

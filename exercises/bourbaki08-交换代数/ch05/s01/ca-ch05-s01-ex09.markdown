## 题面

**第 9 题**

证明商整环 $\mathbf{Z}[\mathbf{X}] / (\mathbf{X}^2 +4)$ 不是整闭的，尽管 $\mathbf{Z}[\mathbf{X}]$ 是整闭的。

## 解答

$T^2+4$ 在 $\mathbb Q[T]$ 不可约，且首一除法给出 $\mathbb Z[T]/(T^2+4)$ 到 $\mathbb Q[T]/(T^2+4)$ 的单射。因此它是整环，等同于 $\mathbb Z[2i]\subset\mathbb Q(i)$。其分式域包含 $i=(2i)/2$，而 $i$ 满足首一式 $T^2+1=0$，但 $i\notin\mathbb Z[2i]$。另一方面 $\mathbb Z[T]$ 由 Gauss 引理为唯一分解整环，因而整闭。

---

## 题面

a) 设 $\mathbf{K}$ 是特征为 $p > 0$ 的域。一个有限次的代数扩张 $\mathbf{F}$ （$\mathbf{K}$ 上的）被称为例外的，如果它在 $\mathbf{K}$ 上不是可分的，并且它不包含任何元素 $x \notin K$ 是 $p$ -根式的（在 $K$ 上），换句话说，如果 $F^p \cap K = K^p$ （V，第151页，习题3）。证明如果 $F$ 是例外的并且如果 $E = F_s$ , $z \in F$ , $z \notin E$ 且 $z^p \in E$ ，则对每个 $t \in K$ 我们有 $z^p \notin E^p(t)$ （注意，否则我们会有 $E^p(t) = E^p(t^p)$ 因此 $t \in F^p$ ).

b) 反之，设E是K的有限次可分代数扩张，并设 $x \in E$ 使得对于每个 $t \in K$ 我们有 $x \notin E^p(t)$ 。设 $F = E(x^{1/p})$ ，从而 $E = F_s$ 。证明 F 是 K 的例外扩张。（如果存在 $y \in F$ 使得 $y \notin E$ 且 $y^p = z \in K$ ，证明我们将有 $z \in E^p(x)$ ；这将蕴含 $z \in E^p$ ，因此 $y \in E$ ，这是一个矛盾。）

K 的有限次可分扩张 E 称为强可分的，如果域 $E^{p}(t)$ （其中 t 遍历 K）的并集不同于 E；因此这等同于说 $E = F_{s}$ ，其中 F 是 K 的一个不可分例外扩张。K 的强可分扩张不可能是完全域。

c) 证明如果 E 是 K 的强可分扩张，则不可能 $[E:E^{p}]=p$ （用反证法论证，表明 $[E:E^{p}]=p$ 将意味着 $\mathrm{E}^{p}(t)=\mathrm{E}$ 对所有 $t\in K$ 使得 $t\notin K^{p}$ ；另一方面注意，如果 $K\subset E^{p}$ ，则除非 E 是完全的，否则 E 在 K 上不能是强可分的。)

$d$ ) 证明如果 $[\mathbf{K}:\mathbf{K}^p ] = p$ ，则不存在 $\mathbf{K}$ 的强可分扩张，因此也不存在 $\mathbf{K}$ 的例外扩张。

## 解答

**(a)** $z^p\notin E^p$。若它属于 $E^p(t)$，则此后一个扩张必为 $p$ 次，且由 $z^p$ 生成，因为 $t^p\in E^p$。于是 $t\in E^p(z^p)\subseteq F^p$。例外性给出 $t\in K^p\subseteq E^p$，矛盾。

**(b)** 取 $t=0$ 知 $x\notin E^p$，故 $F/E$ 是 $p$ 次纯不可分。若某个 $y\in F\setminus E$ 满足 $y^p=t\in K$，则 $t\notin E^p$ 但 $t\in F^p=E^p(x)$。此为 $p$ 次扩张，故 $E^p(t)=E^p(x)$，与对 $x$ 的假设矛盾。若 $y\in E$ 且 $y^p\in K$，则 $E/K$ 的可分性迫使 $y\in K$。故 $F$ 是所求例外扩张。

**(c)** 先有 $KE^p=E$，因为 $E/KE^p$ 同时可分（由 $E/K$）与纯不可分。也有 $E^p\cap K=K^p$，因为若 $t=y^p\in K,\ y\in E$，则 $y$ 必由可分性在 $K$ 中。如果 $[E:E^p]=p$，由 $KE^p=E$ 可取 $t\in K\setminus E^p$，而 $E^p(t)=E$，与强可分性矛盾。若 $K\subseteq E^p$，前一个等式给出 $E=E^p$，此时也没有强可分性。

**(d)** Frobenius 识别 $E/K$ 和 $E^p/K^p$ 的次数。若 $[K:K^p]=p$，由扩张塔公式得 $[E:E^p]=p$。所以由 (c) 无强可分扩张，再由 (a) 无例外扩张。

---

## 题面

¶ 设 D 是一个体，Z 是它的中心，V 是 D 上一个向量空间。把 D 与 V 的位似子体等同。设 A 是 $\mathrm{End}_{\mathrm{D}}(\mathrm{V})$ 的一个包含 Z 的稠密子环（VIII, 第 129 页，习题 3）。设 E 是 D 的一个包含 Z 的子体，F 是它在 D 中的交换子。证明 Z-代数 $\mathrm{A} \otimes_{\mathrm{Z}} \mathrm{E}$ 同构于 $\mathrm{End}_{\mathrm{F}}(\mathrm{V})$ 的一个稠密子代数（利用 VIII, 第 227 页的习题 14，并考虑 AE 在 $\mathrm{End}_{\mathrm{Z}}(\mathrm{V})$ 中的交换子）。当 E 是 D 的一个极大子体时就是这种情形。

## 解答

$A$ 与左标量 $E$ 在 $\Omega$ 中可交换。由 §12 第 14 题 (a)，$\operatorname{End}_D(V)$ 与 $D$ 在 $Z$ 上线性分离，因此乘法 $A\otimes_Z E\to\operatorname{End}_Z(V)$ 单射，其像为子代数 $AE$。

由于 $A$ 在 $\operatorname{End}_D(V)$ 中稠密，它与 $\operatorname{End}_D(V)$ 在 $\operatorname{End}_Z(V)$ 中有相同的交换子。具体地，若 $u$ 与 $A$ 交换，对给定 $v$ 可用 $A$ 的元素同时逼近某个 $D$ 线性算子在 $v,u(v)$ 上的取值，便知 $u$ 也与整个 $\operatorname{End}_D(V)$ 交换。后者的交换子恰为左标量 $D$。故 $AE$ 的交换子为其中与 $E$ 交换的元素，正是 $F$。再取交换子，就得到 $\operatorname{End}_F(V)$。

$V$ 作为 $A$ 模已是单模，因为稠密性允许将任意非零向量送到任意指定向量。因此它也是单 $AE$ 模。由 Jacobson 稠密性定理，$AE$ 在其双交换子 $\operatorname{End}_F(V)$ 中稠密，给出所求。特别地，若 $E$ 是极大交换子域，则 $F=E$，因为任何与 $E$ 交换的元素与 $E$ 一起生成一个交换子域。这时所得稠密像在 $\operatorname{End}_E(V)$ 中。

---

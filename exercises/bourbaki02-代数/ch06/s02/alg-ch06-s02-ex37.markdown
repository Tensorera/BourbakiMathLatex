## 题面

除非另有明确说明，本文所考虑的所有环均假定为交换环。

设 K 是一个序域，且设 n > 0 为整数，使得 K 的每个元素 x > 0 都等于一个幂 $y^{n}$ ，其中 y > 0 。证明域 $\tilde{K}$ 具有相同的性质。

## 解答

按第 36 题将 $x>0$ 表示为柯西网 $(x_\varepsilon)$。可以只看充分小的指标，此时 $x_\varepsilon\ge a$，其中 $a>0$ 属于 $K$。由假设取 $b>0$ 使 $b^n=a$，并取各 $x_\varepsilon$ 的唯一正 $n$ 次根 $y_\varepsilon$。正数的 $n$ 次幂严格递增，故 $y_\varepsilon\ge b$。对任意两个这样的指标，由幂差分解，
$$
|y_\varepsilon-y_\eta|\, n b^{n-1}
\le |y_\varepsilon^n-y_\eta^n|
=|x_\varepsilon-x_\eta|.
$$
故 $(y_\varepsilon)$ 也是柯西网，代表一个正元素 $y\in\widetilde K$。逐项取幂给出 $y^n=x$，如所求。

---

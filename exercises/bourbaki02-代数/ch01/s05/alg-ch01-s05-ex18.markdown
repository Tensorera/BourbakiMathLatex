## 题面

设 $\Gamma$ 是集合 E 的一个置换群。设 A 和 B 是 E 的两个子集，互为补集且在 $\Gamma$ 下稳定。记 $\Gamma_{A}$ 和 $\Gamma_{B}$ 为由 $\Gamma$ 中的置换分别限制到 A 和 B 上所得的群，并记 $\Delta_{A}$ 和 $\Delta_{B}$ 为 $\Gamma$ 中分别保持 A 的每个元素和 B 的每个元素不变的子群。证明 $\Delta_{A}$ 和 $\Delta_{B}$ 是 $\Gamma$ 的正规子群，且 $\Gamma_{A}$ 同构于 $\Gamma/\Delta_{A}$，$\Gamma_{B}$ 同构于 $\Gamma/\Delta_{B}$；若 $\Delta_{AB}$ （相应地 $\Delta_{BA}$）表示 $\Delta_{A}$ （相应地 $\Delta_{B}$）中置换限制到 B（相应地 A）上所得的群，证明商群 $\Gamma_{A}/\Delta_{BA}$，$\Gamma_{B}/\Delta_{AB}$ 和 $\Gamma/(\Delta_{A}\Delta_{B})$ 是同构的（使用习题 8）。

## 解答

限制到 $A$ 和 $B$ 分别给出满同态 $\rho_A:\Gamma\to\Gamma_A$ 和 $\rho_B:\Gamma\to\Gamma_B$，因为 $A,B$ 在 $\Gamma$ 下不变。它们的核分别是 $\Delta_A,\Delta_B$，于是两个核都正规，且 $\Gamma_A\simeq\Gamma/\Delta_A$、$\Gamma_B\simeq\Gamma/\Delta_B$。

又 $\Delta_{BA}=\rho_A(\Delta_B)$、$\Delta_{AB}=\rho_B(\Delta_A)$，所以它们分别在 $\Gamma_A,\Gamma_B$ 中正规。复合同态 $\Gamma\to\Gamma_A\to\Gamma_A/\Delta_{BA}$ 的核是 $\Delta_B\Delta_A$。事实上，若 $\rho_A(g)=\rho_A(b)$ 对某个 $b\in\Delta_B$ 成立，则 $b^{-1}g\in\Delta_A$，反过来也成立。类似地，$\Gamma\to\Gamma_B/\Delta_{AB}$ 的核是 $\Delta_A\Delta_B$。因为 $\Delta_A,\Delta_B$ 都正规，这两个乘积相等。由同态基本定理，两个商群均与 $\Gamma/(\Delta_A\Delta_B)$ 同构。

---

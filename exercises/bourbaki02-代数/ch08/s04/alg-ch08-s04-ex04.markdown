## 题面

设 M 是一个模，它是子模族 $(\mathrm{M}_{\alpha})_{\alpha\in\mathrm{I}}$ 的直和。证明子模 $M_{\alpha}$ 在 M 的所有自同构下稳定当且仅当每个同态 $M_{\alpha}\to M_{\beta}$（其中 $\alpha\neq\beta$）都为零。

## 解答

若 $f:M_\alpha\to M_\beta$ 非零且 $\alpha\ne\beta$，将其延拓为在其他直和因子均为零的自同态 $\widetilde f$。则 $\widetilde f^2=0$，故 $1+\widetilde f$ 是自同构，逆为 $1-\widetilde f$。它将某个 $M_\alpha$ 的元素送到具有非零 $M_\beta$ 分量的元素，所以不保持 $M_\alpha$。反过来，若从 $M_\alpha$ 到所有其他因子的同态都为零，则任一自同构限制到 $M_\alpha$，再投影到其他因子，皆为零。故它将 $M_\alpha$ 送入自身。对其逆应用同样结论便得到相等。

---

## 题面

**第 6 题**

证明一个（实）李代数是紧的，当且仅当它存在一组基 $(e_{\lambda})_{\lambda\in\mathrm{L}}$，使得结构常数 $\gamma_{\lambda\mu\nu}$ 关于 $\lambda,\mu,\nu$ 反对称（即它们满足 $\gamma_{\lambda\mu\nu}=-\gamma_{\mu\lambda\nu}=-\gamma_{\lambda\nu\mu}$）。

## 解答

若 Lie 代数紧型，取正定不变内积及正交规范基。则 \(\gamma_{\lambda\mu\nu}=([e_\lambda,e_\mu]|e_\nu)\)。Lie 括号的反对称性给头两指标交换变号，不变性使每个 \(\operatorname{ad}e_\lambda\) 斜伴随，给后两指标交换变号。反之，给定这样的基，使它正交规范，后两指标的反对称性即给所有 \(\operatorname{ad}x\) 的斜伴随性，故所得正定内积不变。由 no. 3 命题 1 即紧型。

---

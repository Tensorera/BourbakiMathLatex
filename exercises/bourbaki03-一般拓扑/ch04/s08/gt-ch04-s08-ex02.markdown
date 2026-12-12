## 题面

设 $(\varepsilon_{n})$ 是趋于 0 的有限数 $>0$ 的一个严格递减序列。对每个 $x \in \mathbb{R}$ ，令 $r_{n}(x)$ 为 $\varepsilon_{n}$ 的那个倍数，它是 $x$ 的精确到 $\varepsilon_{n}$ 的不足近似。则序列 $(r_{n}(x))$ 对一切 $x \in \mathbb{R}$ 递增，当且仅当 $\varepsilon_{n}$ 是 $\varepsilon_{n+1}$ 的整数倍（对每个 $n$ ）。

## 解答

$r_n(x)=\varepsilon_n\lfloor x/\varepsilon_n\rfloor$，即不超过 $x$ 的最大网格点。若 $\varepsilon_n/\varepsilon_{n+1}$ 为整数，则第 $n$ 层网格包含于下一层，因而最大网格点不减。反之将 $x=\varepsilon_n$ 代入，$r_n(x)=x$，而 $x\ge r_{n+1}(x)\ge r_n(x)$，故 $x$ 是下一层网格点。

---

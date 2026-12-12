## 题面

**第 9 题** ¶

设 A 为 Lasker 完全整闭整环（第四章 §2，习题 23）。进一步假设，对 A 中所有 ，与 A/Ax 弱伴随的素理想 $x \neq 0$（第四章 § 1，习题 17）全都具有高度 1，也就是说对所有 i，$\mathfrak{p}_i$ 不含除自身与 0 以外的素理想（参见第七章 § 1，第 6 节）。证明在这些条件下 A 是高度 1 的赋值环的交。（先使用第四章 § 1 的习题 17 (i)，证明 A 是所有环  的交，其中 p 遍历高度 1 的素理想所成集合。然后使用第四章 § 2，习题 23 的条件（），证明这些局部环  完全整闭。最后应用习题 8。）当 A 是每个理想都具有单个准素分解的 Lasker 完全整闭整环时，上述假设特别得到满足（第四章 § 2，习题 26）。$p_{i}$$A_{p}$$A_{p}$$LA_{I}$ 完全整闭。最后应用习题 8。）当 A 是每个理想都具有单个准素分解的 Lasker 完全整闭整环时，上述假设特别得到满足（第四章 § 2，习题 26）。

## 解答

若 $z=a/b\in\operatorname{Frac}A$ 而 $z\notin A$，则 $a+(b)$ 是 $A/(b)$ 中的非零元。取含其零化子 $(b):a$ 的一个极小素理想 $\mathfrak p$。它是弱伴随素理想，依假设高度一。而 $z$ 若在 $A_\mathfrak p$ 中，就有 $s\notin\mathfrak p$ 使 $sa\in(b)$，矛盾。所以 $A$ 是所有高度一处 $A_\mathfrak p$ 的交。

证明各 $A_\mathfrak p$ 完全整闭。若 $z=a/b$ 对 $A_\mathfrak p$ 几乎整，就有 $0\ne d\in A$ 使 $d z^n\in A_\mathfrak p$ 对所有 $n\ge0$ 成立（分母可吸收到单位中）。令 $J=d A_\mathfrak p[z]\subset A_\mathfrak p$，这是 $A_\mathfrak p$ 的非零理想，且 $zJ\subseteq J$。令 $I=J\cap A$，则 $J=IA_\mathfrak p$，且 $I$ 含 $d$。对任意 $x\in I$，有 $a x=b z x\in bJ\cap A$，故 $aI$ 含于 $bI$ 关于 $\mathfrak p$ 的饱和。由 Lasker 环的条件 $(\mathrm{LA_I})$，此饱和等于 $(bI):s$ 对某个 $s\notin\mathfrak p$ 成立。于是 $saI\subseteq bI$，即 $(sz)I\subseteq I$。因 $I\ne0$，$sz$ 对 $A$ 几乎整，故 $sz\in A$，得到 $z\in A_\mathfrak p$。所以 $A_\mathfrak p$ 完全整闭。对每个高度一的 $\mathfrak p$，应用练习 8（$A_\mathfrak p$ 是一维局部整环），合并这些交即可。

若每个理想有唯一的约化准素分解，则由第 IV 章 §2 练习 26，在整环中每个非零素理想都是极大的，故每个非零弱伴随素理想均高度一。对非零主理想，任何弱伴随素理想都包含该主理想，因而非零，所需假设遂成立。

---

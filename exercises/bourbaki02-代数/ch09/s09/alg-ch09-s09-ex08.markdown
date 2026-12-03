## 题面

设 A 为环 $\mathbf{Z}/(4)$ ，E 为左 A-模 $\mathbf{Z}/(2)$ ；若令 $Q(0)=0$ ，且令 $Q(u)=1$ （对 E 中唯一的元素 $u\neq0$ ），则 Q 是 E 上的一个二次型。证明 A-模 C(Q) 与 $\wedge$ E 不同构（可证明 C(Q) 同构于两个同构于 E 的模的直和）。

## 解答

因 $a^2\bmod4$ 仅依赖 $a\bmod2$，有 $Q(au)=a^2Q(u)$。极化型在 $u,u$ 上取值 $2$，其公式 $\Phi(\bar a u,\bar b u)=2ab\bmod4$ 是双线性的，故 $Q$ 确为二次型。

写 $v=\rho_Q(u)$。因 $2v=0$、$v^2=1$，有 $2=0$ 于 $C(Q)$。泛性质给出 $C(Q)\simeq\mathbf F_2[T]/(T^2-1)$，其中 $T$ 对应 $v$。故其 $A$-模为 $E\oplus E$，被 $2$ 消去。另一方面 $\bigwedge E=A\oplus E$，其次数零部分上的乘 $2$ 非零。

---

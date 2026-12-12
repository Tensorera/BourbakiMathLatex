## 题面

**第 7 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记号沿用第2节.VII，$\mathrm{B}_l$ 型。证明 $\mathbf{O}_0^+ (\Psi)$ 是 $\mathbf{SO}(\Psi)$ 的换位子群。（注意 $\mathbf{O}(\Psi)$ 等于 $\{\pm 1\} \times \mathbf{SO}(\Psi)$，因而与 $\mathbf{SO}(\Psi)$ 有相同的换位子群，然后应用《代数学》第IX章§9习题11 b）。）由此推出 $\operatorname{Aut}_e(\mathfrak{g}) = \mathbf{O}_0^+ (\Psi)$。

## 解答

奇维下 $-I$ 的行列式为负，故 $O(\Psi)=\{\pm I\}\times SO(\Psi)$，交换子群相同。代数第 IX 章 §9 习题 11(b) 将其识别为 $O_0^+(\Psi)$。

为识别初等群，取分裂对角环面。Bruhat 分解给 $SO(\Psi)(k)$ 由环面与各根幺幂群生成，因为 Weyl 代表也可由相应秩一根元写成。根生成群的伴随像是 $\operatorname{Aut}_e$（§10 习题 5），且它在 $SO$ 中正规。模掉它只剩交换的对角像。反之，若 $u_\alpha(s)$ 是根元，取环面元 $t$ 使 $\alpha(t)\ne1$，则 $[t,u_\alpha(s/(\alpha(t)-1))]=u_\alpha(s)$。根生成群正好是交换子群。奇维 $SO$ 的伴随映射无核，因此给 $\operatorname{Aut}_e=O_0^+(\Psi)$。

---

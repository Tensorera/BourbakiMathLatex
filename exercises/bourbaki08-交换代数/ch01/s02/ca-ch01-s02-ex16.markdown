## 题面

**第 16 题**

设 A 是环， $a$ 是 A 的元素。证明下列性质等价。

$(\alpha)$ $a \in aAa$ 。

(β) aA 是模 $A_{d}$ 的直因子。

(γ) $A_{d}/aA$ 是平坦右 A-模。

(δ) 对 A 的每个左理想 b， $aA \cap b = ab$ 。

（利用第 6 目命题 7 的推论证明 $(\gamma)$ 与 $(\delta)$ 的等价性，并直接证明 $(\delta)$ 蕴含 $(\alpha)$ 且 $(\alpha)$ 蕴含 $(\beta)$ ，办法是证明存在幂等元 $e \in a\mathbf{A}$ 使 $e\mathbf{A} = a\mathbf{A}$ 。）

## 解答

对左理想 $\mathfrak b$，把 $aA\hookrightarrow A$ 与 $A/\mathfrak b$ 张量，得到 $aA/(aA)\mathfrak b\to A/\mathfrak b$，其核为
$$
(aA\cap\mathfrak b)/(aA)\mathfrak b=(aA\cap\mathfrak b)/a\mathfrak b .
$$
由第 6 目的平坦商判别法，这些核全为零等价于 $A_d/aA$ 平坦，所以 $(\gamma)\Leftrightarrow(\delta)$。由 $(\delta)$ 取 $\mathfrak b=Aa$，因 $a\in aA\cap Aa$ 得 $a\in aAa$。若 $a=aba$，令 $e=ab$，则 $e^2=e$，$eA=aA$（$e$ 属于 $aA$ 而 $ea=a$），故 $aA$ 是 $A_d=eA\oplus(1-e)A$ 的直因子。最后 $(\beta)$ 使商为自由模的直因子，因而平坦。

---

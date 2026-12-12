## 题面

**第 6 题**

设 A 为 Noether 环，I 与 J 为内射 A-模。证明 A-模 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{I},\mathrm{J})$ 是平坦的（参见命题 6, b)）。

## 解答

取任意理想 $L$，令 $F$ 为 $A/L$ 的有限秩自由分解。在每项自然有
$F_i\otimes_A\operatorname{Hom}(I,J)\simeq\operatorname{Hom}(\operatorname{Hom}(F_i,I),J)$。
与微分相容。因 $I$ 内射，内部 Hom 复形的正次上同调消失；因 $J$ 内射，取外部 Hom 保持正合，故 $\operatorname{Tor}_{>0}(A/L,\operatorname{Hom}(I,J))=0$。特别对每个有限生成理想的商，第一 Tor 消失，给平坦性。

---

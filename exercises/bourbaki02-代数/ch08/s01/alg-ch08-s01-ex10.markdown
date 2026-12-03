## 题面

设 A 是环，a 与 b 是 A 的两个双边理想。若环 A/a 与 A/b 都是左阿廷的（相应地，左诺特的），则环 A/a∩b 亦然；与此相对，环 A/ab 不一定是左阿廷的（相应地，左诺特的）。

## 解答

对角映射使 $A/(\mathfrak a\cap\mathfrak b)$ 作为左 $A$-模嵌入 $A/\mathfrak a\oplus A/\mathfrak b$。商环的左理想就是它作为左 $A$-模的子模，阿廷性与诺特性都对有限直和及子模保持，故得断言。

反例取域 $k$ 和无限维 $k$-空间 $V$，赋予 $A=k\oplus V$ 乘法 $(a,v)(b,w)=(ab,aw+bv)$，置 $\mathfrak a=\mathfrak b=0\oplus V$。两个商都是 $k$，而 $\mathfrak a\mathfrak b=0$。$V$ 的各线性子空间都是理想，故 $A$ 既非阿廷也非诺特。

---

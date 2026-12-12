## 题面

设 $A, B, C$ 为逻辑理论 $\mathfrak{G}$ 中的关系。证明以下关系是 $\mathfrak{G}$ 中的定理：

$$
\begin{array}{c} A \Longrightarrow (B \Longrightarrow A), \\ (A \Longrightarrow B) \Longrightarrow ((B \Longrightarrow C) \Longrightarrow (A \Longrightarrow C)), \\ A \Longrightarrow ((\text {非} A) \Longrightarrow B), \\ (A \text {或} B) \Longleftrightarrow ((A \Longrightarrow B) \Longrightarrow B), \\ (A \Longleftrightarrow B) \Longleftrightarrow ((A \text {且} B) \text {或} ((\text {非} A) \text {且} (\text {非} B))), \\ (A \Longleftrightarrow B) \Longleftrightarrow \text {非} ((\text {非} A) \Longleftrightarrow B), \\ (A \Longrightarrow (B \text {或} (\text {非} C))) \Longleftrightarrow ((C \text {且} A) \Longrightarrow B), \\ (A \Longrightarrow (B \text {或} C)) \Longleftrightarrow (B \text {或} (A \Longrightarrow C)), \\ (A \Longrightarrow B) \Longrightarrow ((A \Longrightarrow C) \Longrightarrow (A \Longrightarrow (B \text {且} C))), \\ (A \Longrightarrow C) \Longrightarrow ((B \Longrightarrow C) \Longrightarrow ((A \text {或} B) \Longrightarrow C)), \\ (A \Longrightarrow B) \Longrightarrow ((A \text {且} C) \Longrightarrow (B \text {且} C)), \\ (A \Longrightarrow B) \Longrightarrow ((A \text {或} C) \Longrightarrow (B \text {或} C)). \end{array}
$$

## 解答

用 §3 的演绎准则 C14、排中律 C10、二情况推演 C18 和合取规则。临时假设关系各自的真假可以作一个有限的证明检查：在任一指定分支中，由文字的真假，用合取、析取的引入及消去、双重否定和 $X\Rightarrow Y=(\neg X)\lor Y$ 逐层推出复合式或其否定；若每个分支都推出原式，逐个用排中律解除临时假设，就得到一条形式证明。因此以下等价式也可用其析取范式直接核对。

依题面顺序核对如下。

1. 假设 $A$，再假设 $B$，仍有 $A$；两次用 C14。
2. 假设两条蕴涵和 $A$，依次用前件消去得到 $B,C$。
3. 假设 $A$ 与 $\neg A$ 得矛盾，因而得 $B$。
4. 右边展开为 $(A\land\neg B)\lor B$，按 $B$ 分情况，恰为 $A\lor B$。
5. 两条相反方向蕴涵同时成立，按 $A$ 分情况，恰表示同真或同假，得到所列析取式。
6. $\neg A\Leftrightarrow B$ 表示 $A$ 和 $B$ 异真值，取否定即同真值。
7. 两边展开均是 $\neg A\lor\neg C\lor B$（结合、交换析取）。
8. 两边展开均是 $\neg A\lor B\lor C$。
9. 假设两条蕴涵和 $A$，分别得 $B,C$，再合取。
10. 假设两条蕴涵和 $A\lor B$，对分支 $A$、$B$ 分别得 $C$，用 C18。
11. 假设 $A\Rightarrow B$ 与 $A\land C$，消去合取得 $A,C$，再由第一假设得 $B$ 后合取。
12. 假设 $A\Rightarrow B$ 与 $A\lor C$。$A$ 分支先得 $B$ 再引入 $B\lor C$；$C$ 分支直接引入同式。析取消去后用 C14。

---

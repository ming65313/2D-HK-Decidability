# Decidability and Complexity of Two-Dimensional Hybrid Product Logics (Research Notes)

[中文说明见下方 / Chinese Version Below](#二维混杂乘积逻辑的可判定性与计算复杂性研究笔记)

This repository contains two working research notes investigating the decidability, effective finite product model property (FMP), and computational complexity of two-dimensional coordinate hybrid product logic (`2D-HK`):

* **Note 1 (`Note1_Basic_2D_HK.pdf`)**: Establishes the effective finite product model property (with explicit computable upper bounds) and exact `TOWER`-completeness for basic `2D-HK` over arbitrary independent relational frames.
* **Note 2 (`Note2_KTDB45_Classification.pdf`)**: Provides a complete classification of decidability and effective FMP across all $15 \times 15 \times 4 = 900$ combinations of `KTDB45` frame classes and four dependency semantics (`Ind`, `Dep_1`, `Dep_2`, `Mut`), together with exact complexity results for all 225 independent products and upper/lower bounds for dependent products.

## Publication Plan & Verification Status

* **Note 1**: All proofs have been verified by the author. I plan to further polish Note 1 and submit it as a formal paper in the future.
* **Note 2**: Shared as an open working note. The main classification results and core proof steps have undergone basic verification by the author, though given the length of the manuscript, readers should treat it as an unrefereed working draft.
* **Use of AI Tools**: Both manuscripts were drafted and formatted in English using AI tools (**Codex** and **Gemini**) based on the author's original Chinese research notes. In Note 1, the core ideas and overall proof strategy were proposed by the author, with AI assisting in formalizing the details. In Note 2, AI tools were used to explore and construct proofs across the 900 combinations building on Note 1's framework. All responsibility for any remaining errors or omissions rests solely with the author.

## Research Trajectory

* **Early Attempts (April 2025 – April 2026)**: I began working on the decidability of hybrid product logics around April 2025. Less familiar with tableau calculi, I focused on purely semantic constructions—aiming to assemble global models from finite local pieces. Prior to April 2026, I spent considerable time attempting the **mosaic method**, trying to characterize the satisfiability of $\varphi$ via the existence of a finite, locally coherent set of mosaics, but the global synchronization imposed by coordinate nominals and `@` operators prevented any breakthrough.
* **Conversation with Prof. Katsuhiko Sano (April 2026)**: At the Asian Workshop on Philosophical Logic in April 2026, I spoke with Katsuhiko Sano, who introduced hybrid product logics. He noted that hybrid products are generally well-behaved in terms of axiomatization, whereas **decidability is the central issue**. That conversation motivated me to keep pushing on this problem.
* **Forest Unraveling + MSO Breakthrough (Summer – October 2026)**: Knowing that `2D-HK` admits a specialized bounded forest unraveling with root back-edges and inherits non-elementary lower bounds from standard $K \times K$, I realized after the summer of 2026 that Monadic Second-Order Logic (MSO) could be the right tool—and if it worked, the method would generalize. In **October 2026**, with the help of AI, combining bounded forest unraveling, MSO elimination of the first factor, and the Elberfeld–Grohe–Tantau (2012) composition theorem yielded the effective FMP and decidability for basic `2D-HK`. Matching the `TOWER` upper bound with the non-elementary lower bound from $K \times K$ established exact `TOWER`-completeness.
* **Frame Extensions & Dependency Semantics (October – December 2026)**: Building on Note 1, AI helped systematically explore all 15 `KTDB45` frame classes. While decidability often transfers from ordinary products to hybrid products, **`KB × KB`** stands out as a sharp exception: nominal-free $KB \times KB$ is decidable (Gagarin, 2024), whereas adding coordinate nominals and `@` makes `Ind(KB, KB)` **undecidable**. Turning to fiberwise dependency semantics (`Dep_1`, `Dep_2`, `Mut`) yielded dramatically better decidability and complexity results, intuitively because allowing dependency makes product models much more flexible.

---

## 二维混合乘积逻辑的可判定性与计算复杂性（研究笔记）

本仓库包含两份关于二维坐标混合乘积逻辑（`2D-HK`）可判定性、有效有限乘积模型性质（FMP）及计算复杂性的研究笔记：

* **Note 1 (`Note1_Basic_2D_HK.pdf`)**：证明了基础二维混合乘积逻辑 `2D-HK` 在任意独立关系框架乘积上具有有效有限乘积模型性质（给出显式可计算上界），且其局部可满足性与有效性均为 `TOWER`-完备的。
* **Note 2 (`Note2_KTDB45_Classification.pdf`)**：完整刻画了 `2D-HK` 在全部 $15 \times 15 = 225$ 种 `KTDB45` 框架类组合及四种依赖语义（独立乘积 `Ind`、单向依赖 `Dep_1` / `Dep_2`、双向依赖 `Mut`）下共 $900$ 种逻辑的可判定性与有效 FMP 边界，并给出了全部 225 种独立乘积的精确复杂度分类以及依赖语义下的复杂度上下界。

### 核验状态、投稿计划与 AI 使用说明

* **Note 1**：证明过程已由作者完成核验，后续计划进一步整理并作为正式论文投稿。
* **Note 2**：作为开放研究笔记公开。作者已对主要结论与核心步骤进行了基础核验，但由于篇幅较长，请读者将其视为未经同行评议的工作底稿。
* **AI 工具使用声明**：两份稿件均基于作者的中文研究手稿，借助 AI 工具（**Codex** 和 **Gemini**）完成英文撰写与排版。其中 Note 1 的核心思路与整体证明策略由作者提出，AI 协助补全形式化细节；Note 2 在 Note 1 的基础上由 AI 探索并构建了各类框架条件与依赖语义下的具体证明。文中可能存在的任何错误均由作者本人承担。

### 研究历程

* **早期探索（2025 年 4 月 – 2026 年 4 月）**：我自 2025 年 4 月左右开始关注混合乘积逻辑的可判定性问题。由于不熟悉表列（tableau）等证明论方法，我一直试图走纯粹的语义路径——希望通过局部有限的信息片段来逐步拼装出全局模型。2026 年 4 月之前，我长期尝试使用**马赛克块（mosaic）**方法，试图证明 $\varphi$ 可满足当且仅当存在一组局部自洽的有限拼图块（mosaic system），但由于名义词和 `@` 算子带来的全局刚性约束，这一路线始终未能取得突破。
* **与 Sano 教授的交流（2026 年 4 月）**：在 2026 年 4 月的亚洲哲学逻辑会议上，我与该逻辑的提出者 Katsuhiko Sano 教授进行了交流。他告诉我，混合乘积的公理化往往具有良好的表现，但**可判定性才是关键问题**。这次交流让我决定继续深耕该方向。
* **树展开与 MSO 突破（2026 年暑期 – 2026 年 10 月）**：我早就注意到混合乘积语义允许一种特殊的有界森林展开（保留指向名义词根的回边），也知道标准双模态逻辑 $K \times K$ 的复杂度是非初等的（non-elementary），这意味着二维混合乘积的复杂度必然同样是非初等的。2026 年暑假后，我意识到一元二阶逻辑（MSO）非常适合处理高复杂度的树形判定任务，将混合乘积与 MSO 结合或许是一条可行的进路，且一旦成功便有望推广。**2026 年 10 月**，在 AI 的帮助下，通过“有界森林展开 + MSO 第一因子消去 + Elberfeld–Grohe–Tantau (2012) 无界不交并有限替换定理”成功得到了基础 `2D-HK` 的有效有限乘积模型性质与可判定性，并结合 $K \times K$ 的非初等下界确认其复杂度为 **`TOWER`-complete**。
* **KTDB45 推广与依赖语义（2026 年 10 月 – 12 月）**：随后我让 AI 在上述工作的基础上尝试解决更多的框架条件。大多数时候，当基础框架类的普通乘积可判定时，其混合乘积也是可判定的；但 **`KB × KB`** 是一个值得注意的反例——无名义词的 $KB \times KB$ 是可判定的（Gagarin, 2024），一旦加入坐标名义词和 `@` 算子，独立混合乘积 `Ind(KB, KB)` 就变成了**不可判定的**。随后我转向了依赖语义（`Dep_1`, `Dep_2`, `Mut`），发现允许维度间的依赖会得到好得多的可判定性与复杂度结果，这直观上是因为允许依赖让积模型变得更加灵活。

---

## Citation / 引用格式

Both notes are unrefereed working manuscripts shared openly for reference. If you wish to cite this repository, you can use (两份笔记均为未经同行评议的公开研究底稿，如需引用可使用以下格式):

```bibtex
@misc{Lu2026_2DHK,
  author       = {Mingzheng Lu},
  title        = {Decidability and Complexity of Two-Dimensional Hybrid Product Logics (Research Notes)},
  year         = {2026},
  howpublished = {\url{[https://github.com/YOUR_USERNAME/YOUR_REPO_NAME](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME)}},
  note         = {Working research notes (Note 1: Basic 2D-HK; Note 2: KTDB45 Classification)}
}
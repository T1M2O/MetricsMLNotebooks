## Textbook & Notebook Index / 教科書・実習対応表

[公式サイト](https://causalml-book.org/) · [公式PDF](https://causalml-book.org/chapters/CausalML_book_2022.pdf)

対象：Applied Causal Inference Powered by ML and AI, Version 0.1.2 (May 3, 2026).

- ページ番号は本文表記。PDFビューアでは +10 ページ。公式PDFリンクは当該版を前提とする。
- Notebook番号と掲載ページはPDFの記載・埋め込みリンクに基づく。関連節は内容に基づく参考対応。
- 「追加」はPDFに独立したNotebook番号がない関連ファイル。
- RはR MarkdownとR Notebookの両方を掲載。

### Chapter Index / 章一覧

| Chapter | 内容 | 開始ページ | Folder |
| --- | --- | --- | --- |
| [Ch. 0](#chapter-0) | 因果推論とAIの概要 | [p. 4](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=14) | — |
| [Ch. 1](#chapter-1) | 線形回帰による予測と推論 | [p. 11](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=21) | [PM1](./PM1) |
| [Ch. 2](#chapter-2) | ランダム化比較試験 | [p. 43](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=53) | [CM1](./CM1) |
| [Ch. 3](#chapter-3) | 高次元線形回帰 | [p. 69](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=79) | [PM2](./PM2) |
| [Ch. 4](#chapter-4) | 高次元モデルの統計的推論 | [p. 105](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=115) | [PM2](./PM2) |
| [Ch. 5](#chapter-5) | 条件付き無視可能性 | [p. 132](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=142) | — |
| [Ch. 6](#chapter-6) | 線形構造方程式 | [p. 152](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=162) | [CM2](./CM2) |
| [Ch. 7](#chapter-7) | DAGと非線形構造方程式 | [p. 172](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=182) | [CM3](./CM3) |
| [Ch. 8](#chapter-8) | 非線形回帰 | [p. 200](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=210) | [PM3](./PM3) |
| [Ch. 9](#chapter-9) | 非線形モデルの統計的・因果推論（DML） | [p. 237](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=247) | [PM4](./PM4) |
| [Ch. 10](#chapter-10) | 特徴量エンジニアリング | [p. 277](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=287) | [PM5](./PM5) |
| [Ch. 11](#chapter-11) | DAG・Good and Bad Controls | [p. 309](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=319) | [CM3](./CM3) |
| [Ch. 12](#chapter-12) | 未観測交絡・操作変数・代理変数 | [p. 327](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=337) | [AC1](./AC1) |
| [Ch. 13](#chapter-13) | IV・代理変数モデルのDMLと弱識別 | [p. 356](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=366) | [AC2](./AC2) |
| [Ch. 14](#chapter-14) | 異質な処置効果の統計的推論 | [p. 376](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=386) | [T](./T) |
| [Ch. 15](#chapter-15) | 異質な処置効果の推定と検証 | [p. 397](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=407) | [T](./T) |
| [Ch. 16](#chapter-16) | 差の差法 | [p. 460](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=470) | [T](./T) |
| [Ch. 17](#chapter-17) | 回帰不連続デザイン | [p. 479](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=489) | [T](./T) |

<a id="chapter-0"></a>
### Chapter 0 — 因果推論とAIの概要

本文開始：[p. 4](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=14)

専用Notebookの記載なし。

## Core Material / 基礎編

<a id="chapter-1"></a>
### Chapter 1 — 線形回帰による予測と推論

本文開始：[p. 11](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=21) · Folder: [PM1](./PM1)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 1.8.1 | 1.5 | [p. 36](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=46) | 賃金予測 | [Python](./PM1/python-ols-and-lasso-for-wage-prediction.ipynb) | [Rmd](./PM1/r-ols-and-lasso-for-wage-prediction.Rmd) | [R](./PM1/r-ols-and-lasso-for-wage-prediction.irnb) |
| 1.8.2 | 1.5 | [p. 37](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=47) | 賃金格差 | [Python](./PM1/python-ols-and-lasso-for-wage-gap-inference.ipynb) | [Rmd](./PM1/r-ols-and-lasso-for-wage-gap-inference.Rmd) | [R](./PM1/r-ols-and-lasso-for-wage-gap-inference.irnb) |
| 1.8.3 | 1.3 | [p. 37](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=47) | 過学習 | [Python](./PM1/python-linear-model-overfitting.ipynb) | [Rmd](./PM1/r-linear-model-overfitting.Rmd) | [R](./PM1/r-linear-model-overfitting.irnb) |

<a id="chapter-2"></a>
### Chapter 2 — ランダム化比較試験

本文開始：[p. 43](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=53) · Folder: [CM1](./CM1)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 2.6.1 | 2.1 | [p. 62](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=72) | ワクチンRCT | [Python](./CM1/python-rct-vaccines.ipynb) | [Rmd](./CM1/r-rct-vaccines.Rmd) | [R](./CM1/r-rct-vaccines.irnb) |
| 2.6.2 | 2.2 | [p. 62](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=72) | 再就職ボーナスRCT | [Python](./CM1/python-rct-penn-precision-adj.ipynb) | [Rmd](./CM1/r-rct-penn-precision-adj.Rmd) | [R](./CM1/r-rct-penn-precision-adj.irnb) |
| 追加 | 2.2 | — | 精度向上のシミュレーション | [Python](./CM1/python-sim-precision-adj.ipynb) | [Rmd](./CM1/r-sim-precision-adj.Rmd) | [R](./CM1/r-sim-precision-adj.irnb) |

<a id="chapter-3"></a>
### Chapter 3 — 高次元線形回帰

本文開始：[p. 69](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=79) · Folder: [PM2](./PM2)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 3.6.1 | 3.1–3.3 | [p. 91](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=101) | 正則化回帰 | [Python](./PM2/python_linear_penalized_regs.ipynb) | [Rmd](./PM2/r_linear_penalized_regs.Rmd) | [R](./PM2/r_linear_penalized_regs.irnb) |
| 3.6.2 | 3.4 | [p. 92](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=102) | 賃金予測 | [Python](./PM2/python_ml_for_wage_prediction.ipynb) | [Rmd](./PM2/r_ml_for_wage_prediction.Rmd) | [R](./PM2/r_ml_for_wage_prediction.irnb) |

<a id="chapter-4"></a>
### Chapter 4 — 高次元モデルの統計的推論

本文開始：[p. 105](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=115) · Folder: [PM2](./PM2)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 4.8.1 | 4.3 | [p. 125](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=135) | 直交化と非直交化の比較 | [Python](./PM2/python_orthogonal_orig.ipynb) | [Rmd](./PM2/r_orthogonal_orig.Rmd) | [R](./PM2/r_orthogonal_orig.irnb) |
| 4.8.2 | 4.3 | [p. 125](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=135) | 厳密なスパース性での比較 | [Python](./PM2/python_experiment_non_orthogonal.ipynb) | [Rmd](./PM2/r_experiment_non_orthogonal.Rmd) | [R](./PM2/r_experiment_non_orthogonal.irnb) |
| 4.8.3 | 4.2 | [p. 125](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=135) | 経済成長の収束仮説とDouble Lasso | [Python](./PM2/python_convergence_hypothesis_double_lasso.ipynb) | [Rmd](./PM2/r_convergence_hypothesis_double_lasso.Rmd) | [R](./PM2/r_convergence_hypothesis_double_lasso.irnb) |
| 4.8.4 | 4.4 | [p. 125](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=135) | 異質な賃金格差 | [Python](./PM2/python_heterogeneous_wage_effects.ipynb) | [Rmd](./PM2/r_heterogenous_wage_effects.Rmd) | [R](./PM2/r_heterogenous_wage_effects.irnb) |

<a id="chapter-5"></a>
### Chapter 5 — 条件付き無視可能性

本文開始：[p. 132](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=142)

専用Notebookの記載なし。

<a id="chapter-6"></a>
### Chapter 6 — 線形構造方程式

本文開始：[p. 152](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=162) · Folder: [CM2](./CM2)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 6.6.1 | 6.3 | [p. 166](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=176) | コライダーバイアス | [Python](./CM2/python-colliderbias-hollywood.ipynb) | [Rmd](./CM2/r-colliderbias-hollywood.Rmd) | [R](./CM2/r-colliderbias-hollywood.irnb) |

<a id="chapter-7"></a>
### Chapter 7 — DAGと非線形構造方程式

本文開始：[p. 172](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=182) · Folder: [CM3](./CM3)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 7.7.1 | 7.3–7.4, 11.1 | [p. 191](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=201) | DAG I：pgmpy / DAGitty | [Python](./CM3/python-pgmpy.ipynb) | [Rmd](./CM3/r-dagitty.Rmd) | [R](./CM3/r-dagitty.irnb) |
| 7.7.2 | 7.4, 11.A | [p. 191](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=201) | DAG II：dosearch | [Python](./CM3/python-dosearch.ipynb) | [Rmd](./CM3/r-dosearch.Rmd) | [R](./CM3/r-dosearch.irnb) |

<a id="chapter-8"></a>
### Chapter 8 — 非線形回帰

本文開始：[p. 200](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=210) · Folder: [PM3](./PM3)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 8.10.1 | 8.4–8.5 | [p. 231](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=241) | 機械学習による賃金予測 | [Python](./PM3/python-nonlinear-ml-for-wage-prediction.ipynb) | [Rmd](./PM3/r_ml_wage_prediction.Rmd) | [R](./PM3/r_ml_wage_prediction.irnb) |
| 8.10.2 | 8.2–8.3 | [p. 231](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=241) | RF・NNによる関数近似 | [Python](./PM3/python-functional-approximation-by-nn-and-rf.ipynb) | [Rmd](./PM3/r_functional_approximation_by_nn_and_rf.Rmd) | [R](./PM3/r_functional_approximation_by_nn_and_rf.irnb) |

<a id="chapter-9"></a>
### Chapter 9 — 非線形モデルの統計的・因果推論（DML）

本文開始：[p. 237](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=247) · Folder: [PM4](./PM4)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 9.6.1 | 9.2 | [p. 270](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=280) | 銃保有と殺人率のDML | [Python](./PM4/python_dml_inference_for_gun_ownership.ipynb) | [Rmd](./PM4/r_dml_inference_for_gun_ownership.Rmd) | [R](./PM4/r_dml_inference_for_gun_ownership.irnb) |
| 9.6.2 | 7.2, 9.3 | [p. 270](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=280) | 401(k)のDAGによる識別 | [Python](./PM4/python-identification-analysis-of-401-k-example-w-dags.ipynb) | [Rmd](./PM4/r-identification-analysis-of-401-k-example-w-dags.Rmd) | [R](./PM4/r-identification-analysis-of-401-k-example-w-dags.irnb) |
| 9.6.3 | 9.3 | [p. 270](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=280) | 401(k)加入資格と金融資産 | [Python](./PM4/python-dml-401k.ipynb) | [Rmd](./PM4/r-dml-401k.Rmd) | [R](./PM4/r-dml-401k.irnb) |
| 9.6.4 | 9.2 | [p. 270](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=280) | 経済成長の部分線形DML | [Python](./PM4/python_debiased_ml_for_partially_linear_model_growth.ipynb) | [Rmd](./PM4/r_debiased_ml_for_partially_linear_model_growth.Rmd) | [R](./PM4/r_debiased_ml_for_partially_linear_model_growth.irnb) |

<a id="chapter-10"></a>
### Chapter 10 — 特徴量エンジニアリング

本文開始：[p. 277](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=287) · Folder: [PM5](./PM5)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 10.8.1 | 10.2 | [p. 303](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=313) | オートエンコーダ | [Python](./PM5/Autoencoders.ipynb) | [Rmd](./PM5/Autoencoders.Rmd) | [R](./PM5/Autoencoders.irnb) |
| 10.8.2 | 10.4 | [p. 304](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=314) | BERTによる埋め込み | [Python](./PM5/DoubleML_and_Feature_Engineering_with_BERT.ipynb) | — | — |

## Topics / 発展編

<a id="chapter-11"></a>
### Chapter 11 — DAG・Good and Bad Controls

本文開始：[p. 309](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=319) · Folder: [CM3](./CM3)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 11.4.1 | 11.1–11.3 | [p. 322](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=332) | DAG（7.7.1と同一） | [Python](./CM3/python-pgmpy.ipynb) | [Rmd](./CM3/r-dagitty.Rmd) | [R](./CM3/r-dagitty.irnb) |

<a id="chapter-12"></a>
### Chapter 12 — 未観測交絡・操作変数・代理変数

本文開始：[p. 327](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=337) · Folder: [AC1](./AC1)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 12.7.1 | 12.2 | [p. 346](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=356) | 未観測交絡のDML感度分析 | [Python](./AC1/python-sensitivity-analysis-with-sensmakr-and-debiased-ml.ipynb) | [Rmd](./AC1/r-sensitivity-analysis-with-sensmakr-and-debiased-ml.Rmd) | [R](./AC1/r-sensitivity-analysis-with-sensmakr-and-debiased-ml.irnb) |
| 12.7.2 | 12.5 | [p. 346](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=356) | 線形代理変数と出生体重 | [Python](./AC1/python-proxy-controls.ipynb) | [Rmd](./AC1/r-proxy-controls.Rmd) | [R](./AC1/r-proxy-controls.irnb) |

<a id="chapter-13"></a>
### Chapter 13 — IV・代理変数モデルのDMLと弱識別

本文開始：[p. 356](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=366) · Folder: [AC2](./AC2)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 13.5.1 | 13.3 | [p. 372](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=382) | 弱い操作変数 | [Python](./AC2/python-weak-iv-experiments.ipynb) | [Rmd](./AC2/r-weak-iv-experiments.Rmd) | [R](./AC2/r-weak-iv-experiments.irnb) |
| 13.5.2 | 13.1, 13.3 | [p. 372](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=382) | 部分線形IVと経済成長 | [Python](./AC2/python-debiased-ml-for-partially-linear-iv-model.ipynb) | [Rmd](./AC2/r-debiased-ml-for-partially-linear-iv-model.Rmd) | [R](./AC2/r-debiased-ml-for-partially-linear-iv-model.irnb) |
| 13.5.3 | 13.2 | [p. 372](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=382) | 401(k)参加のLATE | [Python](./AC2/python-dml-401k-IV.ipynb) | [Rmd](./AC2/r-dml-401k-IV.Rmd) | [R](./AC2/r-dml-401k-IV.irnb) |

<a id="chapter-14"></a>
### Chapter 14 — 異質な処置効果の統計的推論

本文開始：[p. 376](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=386) · Folder: [T](./T)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 14.4.1 | 14.2 | [p. 394](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=404) | DMLによるCATE | — | [Rmd](./T/dml-for-conditional-average-treatment-effect.Rmd) | [R](./T/dml-for-conditional-average-treatment-effect.irnb) |
| 14.4.2 | 14.2–14.3 | [p. 394](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=404) | CATEの推論 | [Python](./T/CATE-inference.ipynb) | — | — |

<a id="chapter-15"></a>
### Chapter 15 — 異質な処置効果の推定と検証

本文開始：[p. 397](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=407) · Folder: [T](./T)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 追加 | 15.1–15.5 | — | CATEの推定・検証 | [Python](./T/CATE-estimation.ipynb) | — | — |

<a id="chapter-16"></a>
### Chapter 16 — 差の差法

本文開始：[p. 460](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=470) · Folder: [T](./T)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 16.6.1 | 16.4 | [p. 473](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=483) | 最低賃金のDiD | [Python](./T/T-3%20Diff-in-Diff%20Minimum%20Wage%20Example.ipynb) | [Rmd](./T/T-3%20Diff-in-Diff%20Minimum%20Wage%20Example.Rmd) | [R](./T/T-3%20Diff-in-Diff%20Minimum%20Wage%20Example.irnb) |

<a id="chapter-17"></a>
### Chapter 17 — 回帰不連続デザイン

本文開始：[p. 479](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=489) · Folder: [T](./T)

| Notebook | 関連節（参考） | 掲載ページ | 内容 | Python | R Markdown | R Notebook |
| --- | --- | --- | --- | --- | --- | --- |
| 17.6.1 | 17.4 | [p. 492](https://causalml-book.org/chapters/CausalML_book_2022.pdf#page=502) | ProgresaのRDD | [Python](./T/T_4_Regression_Discontinuity_on_Progresa_Data.ipynb) | [Rmd](./T/T_4_Regression_Discontinuity_on_Progresa_Data.Rmd) | [R](./T/T_4_Regression_Discontinuity_on_Progresa_Data.irnb) |

### Resources / 関連資料

- [Data](./data)
- [Python requirements](./requirements.txt)
- [Deprecated notebooks](./deprecated)

---


# Applied Causal ML Notebooks

If you are facing difficulties running a notebook on your environment, try installing the packages in the requirements.txt file of the repo.

```bash
pip install -r requirements.txt
```


# For Contributors

The .Rmd files are auto-generated by a Github Action, whenever one pushes a .irnb (R Jupyter notebook) to one of the main folders of the repo on the main branch. So .Rmd files, should never be altered directly. Only changes to .irnb files should be made. Any change to a .Rmd file will be over-written by the corresponding .irnb file and will not survive the Github Action.

Moreover, whenever a push happens to the main branch, all python and R notebooks and all R Markdown files are stripped from their outputs. It is advisable that you always strip the notebooks before pushing to the repo. You can use `nbstripout --install` on your local git directory, which does this automatically for you. 
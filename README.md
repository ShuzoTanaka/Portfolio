# Portfolio — Shuzo Tanaka

千葉大学大学院で、腰椎MRIから神経の走行を自動で可視化する研究と、そのWebアプリの開発をしています。

研究と企業との共同開発を含むため、アプリのソースコードは非公開です。

## 腰椎MRI Tractography Viewer

腰椎のMRI（DICOM）を読み込むと、AIが神経の領域を抽出し、神経の走行を3Dで表示するWebアプリです。医療機関と連携して開発しています。

![デモ画面](assets/screenshot.png)

※画面は合成データによるものです。

```mermaid
flowchart LR
    A[DICOM] --> B[NIfTIに変換]
    B --> C[AIで神経の領域を抽出]
    C --> D[神経の走行を計算]
    D --> E[ブラウザで3D表示]
```

## 使ってきた技術

| 分野 | 技術 | 使ったところ |
|---|---|---|
| 言語 | Python | 研究とアプリ開発の全般 |
| 深層学習 | PyTorch / PyTorch Lightning / U-Net（2D・3D） | 神経根と硬膜管の抽出 |
| 医用画像 | MRtrix3 / dcm2niix / pydicom | MRIの変換と神経の走行の計算 |
| Webアプリ | Streamlit / Plotly | 画面と3D表示 |
| 実行環境 | Docker | 別のPCでも同じように動かすための環境づくり |
| クラウド | AWS | インターンシップで使用 |

抽出モデルのコードは [lumbar-nerve-segmentation](https://github.com/ShuzoTanaka/lumbar-nerve-segmentation) で公開しています。

## 開発で工夫したこと

- **どのPCでも動くようにした**: もとは仮想環境が4つ必要で、別のPCに移すのが大変でした。Dockerで1つにまとめ、同じ環境で動くようにしました。
- **大量の画像を安定して送れるようにした**: Streamlitの標準機能では、枚数の多いDICOMを取りこぼすことがありました。専用の受け口を作り、失敗したファイルは送り直すようにしました。
- **解析の前に画像の品質を確かめるようにした**: 計算が成り立たない画像では処理を止め、画質に不安がある画像では警告を出して、続けるかどうかを使う人が選べるようにしました。

## 学習

東京大学 松尾・岩澤研究室 大規模言語モデル講座1・2 修了（2026年）

## 学会発表

筆頭・口演で4件（うち英語1件）

## Contact

syuzo.recruit@gmail.com

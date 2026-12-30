# 野鳥と暮らす街、江別

セカンドライフの移住先を探す野鳥好きのシニア層に、江別市での暮らしを提案するWebサイトです。

- デモURL: https://seigo2058.github.io/EbetsuWithBird/

<p align="center">
  <img src="docs/screenshots/ebetsu-top.jpg" alt="トップ" width="410">
  <img src="docs/screenshots/ebetsu-reason.jpg" alt="江別が選ばれる理由" width="410">
</p>

## 概要・背景

- ターゲット: 東京で定年退職を控え、移住先を探している方
- 解決する課題: 授業「Web制作プロジェクト」のテーマである、江別市への移住促進。野鳥観察を生活の一部にした暮らしを提案
- 主な機能:
  - 江別が野鳥の趣味と暮らしに適した理由の紹介
  - 野幌森林公園の周辺施設・散策コースの解説
  - 野幌森林公園に住む野鳥の一覧
- 開発体制: デザイナー×1、エンジニア×1、撮影担当×1（3ヶ月）
- 私の担当: 企画・技術選定・要件定義・コーディング

## 技術スタック・選定理由

- フロントエンド: HTML、CSS、JavaScript — 保守を考慮しない静的サイトのため、プレーンな構成を採用
- ライブラリ: Slick.js (v1.8.1) — 画像のスライドショー。GSAP (v3) ScrollTrigger — 要素が固定されるスクロールアニメーション。jQuery (v3.6)
- バックエンド / DB: なし（静的サイト）
- インフラ: GitHub Pages

## 構成図

```mermaid
flowchart LR
  WEB["HTML / CSS / JavaScript<br>（GitHub Pages）"]
  SLICK["Slick.js + jQuery<br>スライドショー"] --> WEB
  GSAP["GSAP ScrollTrigger<br>スクロールアニメーション"] --> WEB
```

## 工夫した点・苦労した点

- 50代の年齢層に合わせる → 落ち着いたデザインとアニメーションを選択
- スライドショーが意図した動作にならない → 中心の写真が大きくなり、左から右へ順に流れる動きがスムーズになるようコードを調整
- 学び: 江別市の職員さんから現状を聞き、ペルソナに沿ったデザインと動線設計を考えた

## ローカル起動手順

```bash
git clone https://github.com/Seigo2058/EbetsuWithBird.git
cd EbetsuWithBird
python3 -m http.server 8000   # http://localhost:8000
```

## 今後の展望

- スマートフォンでの見やすさを高める
- 野鳥の写真と紹介情報を増やす

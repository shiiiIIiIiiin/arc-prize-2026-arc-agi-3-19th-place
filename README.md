# ARC Prize 2026 — ARC-AGI-3

大阪公立大学の学生チームとして、ARC Prize 2026 の **ARC-AGI-3** に参加しました（Kaggle: [shiiin9](https://www.kaggle.com/shiiin9)）。コンペは 2026年11月2日に終了しています。

ARC-AGI-2 → [arc-prize-2026-arc-agi-2-9th-place](https://github.com/shiiiIIiIiiin/arc-prize-2026-arc-agi-2-9th-place)

## 実績

公開リーダーボード **19位 / 4,923チーム**（43.73、チーム「大阪公立大学 & Maciej & Natalia」、金メダル圏内）

チームの解法は Kaggle の writeup にまとめています → [19th Public LB Place Writeup](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/writeups/19th-public-lb-place-writeup)

> プライベートリーダーボードの結果は 2026年12月4日に発表される予定です。

## 経緯

2026年9月9日に公開リーダーボードで7位（5.68、当時のチーム名 AFF AI CLUB）まで上がりました。マージの直前の10月22日には14位（38.98）でした。締切の約1週間前に他のチームとマージし、最終的に19位で終えました。

## 取り組んだこと

限られた9時間の中で、LLM のエージェントに「どのゲームを考えさせるか」を決める時間配分に力を入れました。

- 公開されていた上位解法に、自作の優先度の式を組み込んだ
- 9時間の本番の走行を約0.5ミリ秒で再現するシミュレータを作り（Python → C++）、GPU を使わずに配分の式を探した

競技中に、ノートブックを Kaggle で2本公開しました。公開当時、公開ノートブックの中でパブリックスコアが1位と2位でした。

- [Duck plus ours](https://www.kaggle.com/code/shiiin9/duck-plus-ours)
- [大阪公立大学 Affectify ARC支部🐙｜31.54 in a Single Sub](https://www.kaggle.com/code/shiiin9/affectify-arc-31-54-in-a-single-sub)

## リーダーボード

**最終：19位**

![ARC-AGI-3 の最終の公開リーダーボード。大阪公立大学 & Maciej & Natalia が19位、43.73点](images/arc-agi-3_lb_final_rank19.png)

**マージ前の最高7位（2026-09-09）**

![ARC-AGI-3 の公開リーダーボード。2026-09-09 に AFF AI CLUB が7位、5.68点](images/arc-agi-3_lb_2026-09-09_rank7.png)

**マージの直前に14位（2026-10-22）**

![ARC-AGI-3 の公開リーダーボード。2026-10-22 に大阪公立大学生AIチームが14位、38.98点](images/arc-agi-3_lb_2026-10-22_rank14.png)

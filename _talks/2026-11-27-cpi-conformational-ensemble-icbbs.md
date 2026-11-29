---
title: "Conformational Ensemble Learning from Molecular Simulations for Structure-Based Compound–Protein Interaction Prediction"
date: 2026-11-27
venue: "ICBBS 2026 (Poster, 4-227)"
presenter: Mayuu Goda
authors:
  - Mayuu Goda
  - Seungeon Lee
  - Takuto Koyama
  - Itsuki Maeda
  - Shigeyuki Matsumoto
  - Yasushi Okuno
affiliation: "Kyoto University Graduate School of Medicine, Department of Biomedical Data Intelligence"
type: talk
format: poster
attendance: offline
conference_title: "International Conference on Biophysics and Biomedical Sciences (ICBBS 2026)"
organizer: "ICBBS 2026 Organizing Committee"
organizer_url: https://www.icbbs2026.org/
location_name: "BEXCO"
address_street: "55 APEC-ro"
address_locality: "Haeundae-gu"
address_region: "Busan"
address_country: KR
start_time: "13:20:00"
end_time: "14:20:00"
description: "Poster at ICBBS 2026 in Busan (presented by Mayuu Goda): training structure-based compound–protein interaction models on multiple docking poses and short MD snapshots instead of a single static complex structure."
content_ja: |
  ## 概要

  ICBBS 2026（第64回日本生物物理学会年会との合同開催、韓国・釜山 BEXCO）でのポスター発表（発表者: Mayuu Goda）。構造ベースの化合物–タンパク質相互作用（CPI）予測において、単一の代表構造ではなく分子シミュレーションで生成した多様な複合体構造を学習データに取り込む効果を検証しました。6標的・2,459 CPI ペアについて、最上位ドッキングポーズのみでは RMSE 約 0.8 でしたが、全ポーズを用いると約 0.7 に改善しました。

  **セッション:** ポスター 4-227（11月27日 13:20–14:20、会場2F）

  **所属:** 京都大学大学院医学研究科 ビッグデータ医科学分野
content_ko: |
  ## 개요

  ICBBS 2026(제64회 일본생물물리학회 연회와 합동 개최, 한국 부산 BEXCO) 포스터 발표(발표자: Mayuu Goda). 구조 기반 화합물–단백질 상호작용(CPI) 예측에서 단일 대표 구조 대신 분자 시뮬레이션으로 생성한 다양한 복합체 구조를 학습 데이터에 포함했을 때의 효과를 검증했습니다. 6개 표적·2,459개 CPI 쌍에 대해 최상위 도킹 포즈만 사용하면 RMSE가 약 0.8이었으나, 모든 포즈를 사용하면 약 0.7로 개선되었습니다.

  **세션:** 포스터 4-227 (11월 27일 13:20–14:20, 2F)

  **소속:** 교토대학 대학원 의학연구과 빅데이터 의과학 분야
links:
  - label: Conference site
    url: https://www.icbbs2026.org/
  - label: Program (PDF)
    url: https://www.icbbs2026.org/main/filedownload.htm?type=link&uid=43
  - label: Abstracts (PDF)
    url: https://www.icbbs2026.org/main/filedownload.htm?type=link&uid=44
---

## Overview

Poster at the International Conference on Biophysics and Biomedical Sciences (ICBBS 2026), held at BEXCO in Busan, Korea, jointly with the 64th Annual Meeting of the Biophysical Society of Japan, presented by Mayuu Goda. Structure-based compound–protein interaction (CPI) prediction usually represents a complex as a single static structure, even though ligand binding in solution involves multiple orientations and local conformations.

For 2,459 CPI pairs across six targets (EGFR, PTPN1, ERK2, PPARG, BACE1, p38), up to 10 docking poses per pair were generated and assigned that pair's bioactivity value, alongside structures from 5 ns short-time molecular dynamics started from those poses; each was encoded with ATOMICA and used to fit a regression model. Training on the top-scoring pose alone gave an RMSE of about 0.8, while training on all poses reduced it to about 0.7, with the same trend on the other metrics and per target.

**Session:** Poster 4-227 (November 27, 13:20–14:20, 2F)

**Affiliation:** Kyoto University Graduate School of Medicine, Department of Biomedical Data Intelligence

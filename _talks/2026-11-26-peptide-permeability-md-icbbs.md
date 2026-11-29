---
title: "Complementing Sequence-Based Peptide Membrane Permeability Prediction Using Structural Responses in Aqueous and Membrane-Like Environments"
date: 2026-11-26
venue: "ICBBS 2026 (Poster, 3-247)"
presenter: Seungeon Lee
authors:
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
organizer: "Korean Society for Structural Biology and The Biophysical Society of Japan"
organizer_url: https://www.icbbs2026.org/
location_name: "BEXCO"
address_street: "55 APEC-ro"
address_locality: "Haeundae-gu"
address_region: "Busan"
address_country: KR
start_time: "13:20:00"
end_time: "14:20:00"
description: "Poster at ICBBS 2026 in Busan: molecular dynamics descriptors of environment-dependent structural responses in water and chloroform, added to HELM-BERT sequence representations to improve cyclic peptide membrane permeability prediction."
content_ja: |
  ## 概要

  ICBBS 2026（第64回日本生物物理学会年会との合同国際会議、韓国・釜山 BEXCO）でのポスター発表。中分子ペプチドの膜透過性予測において、配列表現だけでは説明が難しい透過性差を、分子動力学（MD）シミュレーションから得られる環境依存的な構造応答の記述子で補完しました。

  水とクロロホルムで MD シミュレーションを行い、高誘電率の水相と低誘電率の膜様環境それぞれにおける構造アンサンブルから、三次元構造と分子内・分子間相互作用を反映する記述子を抽出しました。これを HELM-BERT の配列表現と統合したところ、配列のみのモデルより予測精度が向上し、単量体組成や環状結合様式が同一でありながら透過性が大きく異なるペプチド対の識別も改善しました。

  **セッション:** ポスター 3-247（11月26日 13:20–14:20、会場2F）

  **所属:** 京都大学大学院医学研究科 ビッグデータ医科学分野
content_ko: |
  ## 개요

  ICBBS 2026(한국 부산 BEXCO) 포스터 발표. 중분자 펩타이드의 막투과성 예측에서 서열 표현만으로는 설명하기 어려운 투과성 차이를, 분자동역학(MD) 시뮬레이션으로 얻은 환경 의존적 구조 응답 기술자로 보완했습니다.

  물과 클로로포름에서 MD 시뮬레이션을 수행해 고유전율 수상 환경과 저유전율 막 유사 환경 각각의 구조 앙상블을 생성하고, 3차원 구조 및 분자 내·분자 간 상호작용을 반영하는 기술자를 추출했습니다. 이를 HELM-BERT 서열 표현과 통합한 결과 서열 단독 모델보다 예측 성능이 향상되었고, 단량체 조성과 고리 결합 양식이 같으면서도 투과성이 크게 다른 펩타이드 쌍의 구분도 개선되었습니다.

  **세션:** 포스터 3-247 (11월 26일 13:20–14:20, 2F)

  **소속:** 교토대학 대학원 의학연구과 빅데이터 의과학 분야
links:
  - label: Conference site
    url: https://www.icbbs2026.org/
---

## Overview

Poster at the International Conference on Biophysics and Biomedical Sciences (ICBBS 2026), held at BEXCO in Busan, Korea, jointly with the Annual Meeting of the Biophysical Society of Japan.

Medium-sized cyclic and chemically modified peptides must cross the cell membrane to reach intracellular targets, so passive permeability is a key design property. During permeation a peptide passes between the aqueous phase and the membrane interior and can change its three-dimensional structure accordingly — chameleon-like behaviour. Sequence- and monomer-composition-based representations capture constituents and bonding patterns but not these structural changes: an error analysis of our HELM-BERT model on CycPeptMPDB showed it could not adequately separate closely related peptides with identical monomer composition and cyclic bonding patterns but substantially different permeabilities.

We ran molecular dynamics simulations in water and in chloroform to approximate high-dielectric aqueous and low-dielectric membrane-like environments, and extracted descriptors of three-dimensional structure and of intra- and intermolecular interactions from the resulting conformational ensembles. These descriptors summarise environment-induced conformational and interaction-state changes rather than a single static structure. Integrating them with HELM-BERT sequence representations improved permeability prediction over the sequence-only model and better separated the previously confused peptide pairs — evidence that peptides sharing composition and cyclisation can still differ in how they respond structurally to the two environments, and that this difference matters for permeability.

**Session:** Poster 3-247 (November 26, 13:20–14:20, 2F)

**Affiliation:** Kyoto University Graduate School of Medicine, Department of Biomedical Data Intelligence

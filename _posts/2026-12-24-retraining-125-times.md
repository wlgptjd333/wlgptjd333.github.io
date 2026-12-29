---
title: 정확도 99% 모델이 실제로는 20번 중 4번만 맞혔다
description: 비스듬한 어퍼컷을 고치려고 모델을 125번 학습했고, 결국 게임 모델은 바꾸지 않았습니다
tags: [Body Hero]
lang: ko
---

[Body Hero](https://github.com/wlgptjd333/body-hero)는 웹캠 앞에서 펀치와 어퍼컷을 하면 게임 속 글러브가 그대로 움직이는 복싱 게임입니다. 동작은 직접 학습한 작은 모델(파라미터 19,783개)이 7가지로 나눕니다.

이 모델에는 약점이 하나 있습니다. **몸을 비스듬히 돌리고 오른손 어퍼컷을 치면 펀치로 잘못 인식될 때가 있습니다.** 이 약점을 고치려고 데이터를 바꿔 가며 125번 학습했습니다. 결과부터 말하면 게임 모델은 바꾸지 않았습니다. 대신 모델 하나의 점수를 그대로 믿으면 안 된다는 것을 배웠습니다.

## 세운 가설

학습 녹화를 세어 보니 그럴듯한 원인이 보였습니다. 시험은 왼발을 앞에 두고 몸을 돌린 자세였는데, 오른손 어퍼컷 녹화 156개 중 그쪽으로 돌아선 것은 8개뿐이었습니다. 반대쪽은 45개였습니다.

그래서 두 가지를 시험했습니다.

- **깨진 녹화 제외**: 관절 추적이 크게 튄 녹화 19개를 학습에서 뺍니다.
- **회전 증강**: 학습 예의 절반을 세로축으로 돌려 비스듬한 자세를 만듭니다.

평가는 두 가지로 했습니다. 하나는 녹화 묶음 단위 교차검증이고, 다른 하나는 실제 플레이에서 저장한 관절 좌표를 게임 규칙 그대로 다시 재생하는 것입니다. 조건마다 시드를 바꿔 5번씩 학습했습니다.

## 결과

<figure style="margin:0 0 22px">
<svg viewBox="0 0 390 268" role="img" aria-labelledby="f1t" style="width:100%;max-width:560px;height:auto;font-family:inherit">
<title id="f1t">학습 조건별로 비스듬한 오른손 어퍼컷 20번 중 첫 판정이 맞은 횟수. 점 하나가 모델 하나</title>
<line x1="126" y1="6" x2="126" y2="222" stroke="var(--line,#ddd)"/><text x="126" y="239" text-anchor="middle" font-size="12" fill="var(--muted,#666)">0</text>
<line x1="189" y1="6" x2="189" y2="222" stroke="var(--line,#ddd)"/><text x="189" y="239" text-anchor="middle" font-size="12" fill="var(--muted,#666)">5</text>
<line x1="252" y1="6" x2="252" y2="222" stroke="var(--line,#ddd)"/><text x="252" y="239" text-anchor="middle" font-size="12" fill="var(--muted,#666)">10</text>
<line x1="315" y1="6" x2="315" y2="222" stroke="var(--line,#ddd)"/><text x="315" y="239" text-anchor="middle" font-size="12" fill="var(--muted,#666)">15</text>
<line x1="378" y1="6" x2="378" y2="222" stroke="var(--line,#ddd)"/><text x="378" y="239" text-anchor="middle" font-size="12" fill="var(--muted,#666)">20</text>
<text x="252" y="260" text-anchor="middle" font-size="12" fill="var(--muted,#666)">첫 판정이 맞은 횟수 (20번 중)</text>
<text x="114" y="32" text-anchor="end" font-size="12.5" fill="var(--text,#222)">기준</text>
<circle cx="252.0" cy="22.2" r="5" fill="var(--accent,#2f6fed)"><title>기준: 10/20</title></circle>
<circle cx="252.0" cy="33.8" r="5" fill="var(--accent,#2f6fed)"><title>기준: 10/20</title></circle>
<circle cx="365.4" cy="22.2" r="5" fill="var(--accent,#2f6fed)"><title>기준: 19/20</title></circle>
<circle cx="365.4" cy="33.8" r="5" fill="var(--accent,#2f6fed)"><title>기준: 19/20</title></circle>
<circle cx="277.2" cy="28.0" r="5" fill="var(--accent,#2f6fed)"><title>기준: 12/20</title></circle>
<circle cx="214.2" cy="28.0" r="5" fill="var(--accent,#2f6fed)"><title>기준: 7/20</title></circle>
<circle cx="176.4" cy="28.0" r="5" fill="var(--accent,#2f6fed)"><title>기준: 4/20</title></circle>
<circle cx="302.4" cy="28.0" r="5" fill="var(--accent,#2f6fed)"><title>기준: 14/20</title></circle>
<circle cx="289.8" cy="28.0" r="5" fill="var(--accent,#2f6fed)"><title>기준: 13/20</title></circle>
<circle cx="264.6" cy="28.0" r="5" fill="var(--accent,#2f6fed)"><title>기준: 11/20</title></circle>
<line x1="275.9" y1="12" x2="275.9" y2="44" stroke="var(--text,#222)" stroke-width="2"/>
<text x="114" y="75" text-anchor="end" font-size="12.5" fill="var(--text,#222)">깨진 녹화 제외</text>
<circle cx="264.6" cy="71.0" r="5" fill="var(--accent,#2f6fed)"><title>깨진 녹화 제외: 11/20</title></circle>
<circle cx="365.4" cy="71.0" r="5" fill="var(--accent,#2f6fed)"><title>깨진 녹화 제외: 19/20</title></circle>
<circle cx="302.4" cy="71.0" r="5" fill="var(--accent,#2f6fed)"><title>깨진 녹화 제외: 14/20</title></circle>
<circle cx="201.6" cy="71.0" r="5" fill="var(--accent,#2f6fed)"><title>깨진 녹화 제외: 6/20</title></circle>
<circle cx="277.2" cy="71.0" r="5" fill="var(--accent,#2f6fed)"><title>깨진 녹화 제외: 12/20</title></circle>
<line x1="282.2" y1="55" x2="282.2" y2="87" stroke="var(--text,#222)" stroke-width="2"/>
<text x="114" y="118" text-anchor="end" font-size="12.5" fill="var(--text,#222)">회전 ±15도</text>
<circle cx="252.0" cy="114.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±15도: 10/20</title></circle>
<circle cx="239.4" cy="114.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±15도: 9/20</title></circle>
<circle cx="315.0" cy="114.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±15도: 15/20</title></circle>
<circle cx="264.6" cy="114.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±15도: 11/20</title></circle>
<circle cx="214.2" cy="114.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±15도: 7/20</title></circle>
<line x1="257.0" y1="98" x2="257.0" y2="130" stroke="var(--text,#222)" stroke-width="2"/>
<text x="114" y="161" text-anchor="end" font-size="12.5" fill="var(--text,#222)">회전 ±30도</text>
<circle cx="226.8" cy="157.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±30도: 8/20</title></circle>
<circle cx="189.0" cy="151.2" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±30도: 5/20</title></circle>
<circle cx="189.0" cy="162.8" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±30도: 5/20</title></circle>
<circle cx="239.4" cy="157.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±30도: 9/20</title></circle>
<circle cx="264.6" cy="157.0" r="5" fill="var(--accent,#2f6fed)"><title>회전 ±30도: 11/20</title></circle>
<line x1="221.8" y1="141" x2="221.8" y2="173" stroke="var(--text,#222)" stroke-width="2"/>
<text x="114" y="204" text-anchor="end" font-size="12.5" fill="var(--text,#222)">제외 + 회전 ±30도</text>
<circle cx="315.0" cy="194.2" r="5" fill="var(--accent,#2f6fed)"><title>제외 + 회전 ±30도: 15/20</title></circle>
<circle cx="315.0" cy="205.8" r="5" fill="var(--accent,#2f6fed)"><title>제외 + 회전 ±30도: 15/20</title></circle>
<circle cx="239.4" cy="200.0" r="5" fill="var(--accent,#2f6fed)"><title>제외 + 회전 ±30도: 9/20</title></circle>
<circle cx="252.0" cy="194.2" r="5" fill="var(--accent,#2f6fed)"><title>제외 + 회전 ±30도: 10/20</title></circle>
<circle cx="252.0" cy="205.8" r="5" fill="var(--accent,#2f6fed)"><title>제외 + 회전 ±30도: 10/20</title></circle>
<line x1="274.7" y1="184" x2="274.7" y2="216" stroke="var(--text,#222)" stroke-width="2"/>
</svg>
<figcaption class="muted" style="font-size:15px">점 하나가 모델 하나, 세로선은 평균. 기준은 예전에 학습한 5개와 이번 5개를 합쳐 10개입니다.</figcaption>
</figure>

회전 증강은 오히려 나빴습니다. ±30도로 돌린 모델은 20번 중 평균 7.6번만 맞았습니다.

그런데 더 눈에 띈 것은 맨 윗줄입니다. **같은 데이터와 같은 설정으로 시드만 바꿨는데 4번부터 19번까지 갈렸습니다.** 조건 사이의 차이보다 시드 사이의 차이가 더 컸습니다.

## 검증 정확도로는 보이지 않았다

이번에 학습한 기준 모델 5개를 검증 정확도 순서로 놓으면 이렇습니다.

| 검증 정확도 | 비스듬한 어퍼컷 (20번) |
|---:|---:|
| 99.09% | 10 |
| 98.91% | 12 |
| 98.75% | 7 |
| 98.64% | 19 |
| 98.26% | 19 |

검증 정확도는 1%p 안에 모여 있지만 실제 성적은 7번에서 19번까지입니다. 점수가 가장 낮은 모델이 오히려 19번을 맞혔습니다. 제목의 4번은 예전에 학습한 모델로, 검증 정확도는 98.7%였습니다.

검증 데이터의 오른손 어퍼컷 녹화 31개 중 시험과 같은 방향으로 돌아선 것은 1개뿐입니다. 전체 정확도만 보면 이런 약점이 드러나기 어렵습니다.

## 가설은 왜 틀렸나

어퍼컷이 가장 높이 올라간 순간의 자세를 재 보았습니다.

- **치는 순간에는 몸이 비스듬하지 않았습니다.** 준비할 때는 몸이 돌아가 있지만, 오른손을 올리면 오른쪽 어깨가 앞으로 나옵니다. 그 순간의 어깨 방향은 정면 학습 녹화와 비슷했습니다.
- **주먹은 몸이 아니라 카메라를 향했습니다.** 몸을 돌리고 서도 화면 쪽으로 치기 때문입니다. 몸 전체를 돌리는 증강은 주먹까지 옆으로 돌려서, 실제로는 하지 않는 동작을 만들었습니다.

증강이 역효과를 낸 이유가 이것이라고 보고 있지만, 따로 검증하지는 않았습니다.

## 그래서 바꾸지 않았다

"제외 + 회전 ±30도"는 교차검증에서 기준보다 0.95%p 높았습니다. 이 숫자만 봤다면 모델을 바꿨을지도 모릅니다. 하지만 플레이 기록에서는 비스듬한 어퍼컷이 나아지지 않았고, 정면 동작은 317번 중 280번으로 기준(297번)보다 떨어졌습니다.

지금 게임에 들어 있는 모델은 비스듬한 어퍼컷 14번, 정면 동작 310번입니다. 이보다 확실히 나은 것이 없어서 그대로 두었습니다.

## 다음부터 바꿀 것

1. **모델을 하나씩 비교하지 않는다.** 시드 5개 이상을 학습해 평균과 흩어진 정도를 같이 봅니다.
2. **고치려는 동작을 시험에 직접 넣는다.** 전체 정확도는 약점을 가립니다.
3. **증강을 만들기 전에 실제 자세를 먼저 잰다.** 이번에는 순서가 거꾸로였습니다.

한계도 있습니다. 플레이 기록은 한 사람의 것이고 비스듬한 어퍼컷은 20번뿐입니다. 지금 모델은 이 기록의 일부를 보고 고른 것이라 비교에서 유리했을 수 있습니다. 다음에는 비스듬한 동작을 새로 녹화해, 일부는 시험용으로 따로 두고 다시 비교할 생각입니다.

조건별 전체 결과와 코드는 [실험 보고서](https://github.com/wlgptjd333/body-hero/tree/main/experiments/retrain_angle)에 있습니다.

**덧붙임 (2026.12.29):** 그 뒤 인식 부분을 새로 만들면서 게임 모델을 바꿨습니다. 이 글의 "지금 모델"은 v1.1 모델입니다. 새 모델은 여기서 비교한 125개 중 하나가 아니라, 펀치를 뻗는 도중에 판정하도록 따로 학습한 모델 4개 묶음입니다. 과정은 [새 모델의 실험 기록](https://github.com/wlgptjd333/body-hero/tree/main/experiments/instant_v13)에 있습니다.

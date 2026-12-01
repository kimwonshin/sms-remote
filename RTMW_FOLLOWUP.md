# R3 BiLSTM·R5 TCN 후속 후보

상태: 학습·벤치마크 진행 예정. 완료된 모델만 등록합니다.

실제 촬영에서 좋았던 **RTMW 포함 R5 TCN 97라벨 seed42**, **R3 BiLSTM 97라벨 seed123**을 출발점으로 삼습니다. 두 기존 모델은 계속 선택할 수 있습니다.

| 조합 | 모델/seed | 기존 대비 변경 |
|---|---|---|
| P0 | TCN/42 | 결합 데이터 10%→20% |
| P1 | TCN/42 | 공유 보조 local CTC 0.05 추가 |
| P2 | TCN/42 | 실제 DW/RTMW만 사용, 응급 단어25%·결합15% |
| P3 | BiLSTM/123 | 결합 데이터10%→20%, 기존 local CTC0.1 |
| P4 | BiLSTM/123 | local CTC0.1→0.05 |
| P5 | BiLSTM/123 | 실제 RTMW50%·DW25%·MP25%, 응급 단어25%·결합15% |

명시하지 않은 조건은 기존과 같습니다. 문장/단어 모두 **97 Gloss 단일 CTC**를 사용합니다. 응급 E49는 모든 조건에 포함하며 신체 ‘다리’는 유효 학습자료가 없어 미학습입니다. 기존 자동 UNKNOWN weak gap·유효 질문 감독을 유지하고 confidence는 모델/추출기별 REAL06 자료로 재보정합니다. hybrid는 미보정 상태를 표시합니다.

초기6조건 후 TCN과BiLSTM의 검증 상위 조건을 각각 seed2026으로 재확인해 총8개를 계획합니다. REAL08 문장WER·응급 단어오류·예약 합성devWER를 .35/.25/.40으로 평가해 선정하며, REAL17 Test는 선정에 쓰지 않습니다. RTX2080Ti·FP32·batch8·16epoch·epoch당41924건으로 기존 환경을 유지합니다. 모든 조건이 기존보다 좋아진다고 가정하지 않으며 기존 기준 결과도 함께 보고합니다.

REAL06은 confidence 보정, REAL08은 모델/임계값 선택, 공통 REAL17 Test3330건(문장3015·단어315)은 MP/DW/RTMW별 회귀 벤치마크입니다. 합성 진단은 실제 카메라 정확도가 아니며, 새 실제 촬영의 정량 검증 자료는 제공되지 않았습니다. 원본 UID별 추출기는 시퀀스 전체를 골라 사용하고 좌표를 평균하지 않습니다.

등록 완료 후 앱의 **RTMW R3·R5 후속 후보** 또는 `--models rtmw-followup`으로 새 모델 전체를, **RTMW 후속 아키텍처별 후보** 또는 `--models rtmw-followup-candidate`로 검증 상위 TCN·BiLSTM 두 개를 선택합니다. 기존48개 모델/프리셋과 release 기본값은 유지합니다. 등록 전 해당 프리셋은 서버에서 아직 사용할 수 없습니다.

완료 결과는 `rtmw_r3r5_followup_benchmarking.md`, `rtmw_followup_benchmark.csv`, `rtmw_followup_experiments.json`, `rtmw_followup_metrics.json`, `rtmw_followup_latency.json`, `validation-rtmw-followup.json`에 기록합니다. 가중치·보정 프로필은 GPU 서버에 보존하며 Git에는 넣지 않습니다. pull만으로 가중치가 생성되지는 않습니다.

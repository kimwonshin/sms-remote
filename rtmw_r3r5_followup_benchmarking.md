# R3 BiLSTM·R5 TCN 후속 학습 및 벤치마크

상태: 학습·벤치마크 완료, 원격 등록은 publication-completed.json 별도 확인

사용자가 실제 촬영 테스트에서 좋다고 평가한 R5 TCN seed42와 R3 BiLSTM seed123을 출발점으로 삼는다. 실제 촬영의 정량 정답/고정 세트가 제공되지 않아 카메라 성능 향상을 수치로 단정하지 않는다.

전체 97 Gloss(유효한 S50∪E49)와 하나의 lexical CTC를 고정한다. 응급 E49 양성 자료 전부 유지, 신체 다리는 유효 자료 부재로 미학습. 15fps, FP32, RTX2080Ti, batch8, AdamW3e-4, 16epoch, epoch당41924건. 실제 원본 UID의 추출기 변형은 전체 시퀀스 단위 순환 선택이며 좌표 평균이나 프레임 접합이 아니다.

P0=TCN 결합20%; P1=TCN 공유 localCTC0.05; P2=TCN 실제DW/RTMW+결합15%+응급단어25%; P3=BiLSTM 결합20%+localCTC0.1; P4=BiLSTM localCTC0.05; P5=BiLSTM 실제RTMW50%/DW25%/MP25%+결합15%+단어25%+localCTC0.1. 명시하지 않은 비율은 기존 결합10%, 단어20%, 3추출기 균등. 결합 풀은 DW와RTMW를 함께 사용한다. P0/P1/P3/P4는 기준에 대한 한 요인 비교, P2/P5는 유망 복합 조건이다.

초기6개 후 TCN과BiLSTM 각각 REAL08 문장WER·E49단어오류·예약 합성devWER의 사전 고정 .35/.25/.40 가중 점수로 상위 조건 하나를 선택하고 seed2026으로 재확인한다(총8개). 기존 R3/R5와 새 조건의 검증 점수도 함께 공개하며 새 모델이 항상 더 좋다고 가정하지 않는다.

Train14명; REAL06 보정; REAL08 선정; 고정 REAL17 Test3330건(문장3015+단어315)을 MP/DW/RTMW별 평가한다. Test는 선정에 쓰지 않는다. 반복 후속 실험으로 REAL17은 지속적인 회귀 벤치마크 성격도 있으므로 최종 서비스 성능은 새 카메라/독립 자료로 추가 확인해야 한다. 합성 예약 순서는 Train과 분리되지만 Train 조각을 재사용하므로 실제 미학습 수어 순서 정확도가 아니다.

UNKNOWN은 기존 자동 weak gap 감독을 유지하며 검수된 차렷 정답과 구분한다. 단어/합성 UNKNOWN=-1, 질문은 유효한 원본 감독만, confidence는 각 체크포인트·각 추출기의 REAL06 자체 재보정 및 REAL08 임계값을 사용한다. hybrid는 미보정 표시를 유지한다.

| 모델 | 구분 | epoch | 학습분 | 검증선정점수(낮을수록 좋음) |
|---|---|---:|---:|---:|
| rtmw-data-r5-tcn-u97-seed42 | existing_reference | 16 | 18.0 | 0.02343 |
| rtmw-data-r3-bilstm-u97-seed123 | existing_reference | 16 | 37.8 | 0.01232 |
| rtmw-data-p0-tcn-u97-seed42 | followup | 16 | 18.8 | 0.02108 |
| rtmw-data-p1-tcn-u97-seed42 | followup | 16 | 32.1 | 0.01616 |
| rtmw-data-p2-tcn-u97-seed42 | followup | 16 | 18.9 | 0.03655 |
| rtmw-data-p3-bilstm-u97-seed123 | followup | 16 | 38.3 | 0.01092 |
| rtmw-data-p4-bilstm-u97-seed123 | followup | 16 | 36.8 | 0.01276 |
| rtmw-data-p5-bilstm-u97-seed123 | followup | 16 | 35.7 | 0.00894 |
| rtmw-data-p1-tcn-u97-seed2026 | followup | 16 | 32.0 | 0.01379 |
| rtmw-data-p5-bilstm-u97-seed2026 | followup | 16 | 37.3 | 0.00836 |

## 공통 REAL17 Test 및 합성 진단

| 모델 | 범위/입력/과제 | n | 완전일치% | WER% | MacroF1 | p95ms |
|---|---|---:|---:|---:|---:|---:|
| rtmw-data-r5-tcn-u97-seed42 | actual_REAL17/mediapipe/sentence | 3015 | 98.54 | 0.442 | 0.99592 | 2.250 |
| rtmw-data-r5-tcn-u97-seed42 | actual_REAL17/mediapipe/emergency_word | 315 | 86.98 | 13.016 | 0.90550 | 2.062 |
| rtmw-data-r5-tcn-u97-seed42 | actual_REAL17/dwpose/sentence | 3015 | 96.65 | 1.016 | 0.99216 | 2.051 |
| rtmw-data-r5-tcn-u97-seed42 | actual_REAL17/dwpose/emergency_word | 315 | 88.57 | 11.746 | 0.91850 | 1.996 |
| rtmw-data-r5-tcn-u97-seed42 | actual_REAL17/rtmw/sentence | 3015 | 98.84 | 0.352 | 0.99626 | 2.069 |
| rtmw-data-r5-tcn-u97-seed42 | actual_REAL17/rtmw/emergency_word | 315 | 91.11 | 8.889 | 0.93238 | 1.983 |
| rtmw-data-r5-tcn-u97-seed42 | diagnostic_dev/dwpose/composed_order | 86 | 95.35 | 1.311 | 0.99569 | 4.451 |
| rtmw-data-r5-tcn-u97-seed42 | diagnostic_dev/rtmw/composed_order | 85 | 96.47 | 0.993 | 0.99763 | 4.030 |
| rtmw-data-r5-tcn-u97-seed42 | diagnostic_test/dwpose/composed_order | 74 | 98.65 | 0.385 | 1.00000 | 2.211 |
| rtmw-data-r5-tcn-u97-seed42 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 2.029 |
| rtmw-data-r3-bilstm-u97-seed123 | actual_REAL17/mediapipe/sentence | 3015 | 97.11 | 0.965 | 0.99443 | 4.034 |
| rtmw-data-r3-bilstm-u97-seed123 | actual_REAL17/mediapipe/emergency_word | 315 | 97.46 | 2.540 | 0.97518 | 3.035 |
| rtmw-data-r3-bilstm-u97-seed123 | actual_REAL17/dwpose/sentence | 3015 | 94.53 | 1.750 | 0.98487 | 3.972 |
| rtmw-data-r3-bilstm-u97-seed123 | actual_REAL17/dwpose/emergency_word | 315 | 96.83 | 3.175 | 0.96936 | 2.941 |
| rtmw-data-r3-bilstm-u97-seed123 | actual_REAL17/rtmw/sentence | 3015 | 96.98 | 0.995 | 0.99126 | 3.997 |
| rtmw-data-r3-bilstm-u97-seed123 | actual_REAL17/rtmw/emergency_word | 315 | 97.46 | 2.540 | 0.97416 | 3.184 |
| rtmw-data-r3-bilstm-u97-seed123 | diagnostic_dev/dwpose/composed_order | 86 | 98.84 | 0.328 | 0.98889 | 4.579 |
| rtmw-data-r3-bilstm-u97-seed123 | diagnostic_dev/rtmw/composed_order | 85 | 97.65 | 0.662 | 0.98559 | 4.375 |
| rtmw-data-r3-bilstm-u97-seed123 | diagnostic_test/dwpose/composed_order | 74 | 95.95 | 1.538 | 0.98669 | 4.632 |
| rtmw-data-r3-bilstm-u97-seed123 | diagnostic_test/rtmw/composed_order | 76 | 97.37 | 0.746 | 0.98817 | 4.692 |
| rtmw-data-p0-tcn-u97-seed42 | actual_REAL17/mediapipe/sentence | 3015 | 97.68 | 0.724 | 0.99420 | 2.369 |
| rtmw-data-p0-tcn-u97-seed42 | actual_REAL17/mediapipe/emergency_word | 315 | 90.79 | 9.206 | 0.94578 | 2.363 |
| rtmw-data-p0-tcn-u97-seed42 | actual_REAL17/dwpose/sentence | 3015 | 94.79 | 1.629 | 0.98835 | 2.095 |
| rtmw-data-p0-tcn-u97-seed42 | actual_REAL17/dwpose/emergency_word | 315 | 93.02 | 6.984 | 0.94344 | 2.068 |
| rtmw-data-p0-tcn-u97-seed42 | actual_REAL17/rtmw/sentence | 3015 | 97.98 | 0.633 | 0.99481 | 2.098 |
| rtmw-data-p0-tcn-u97-seed42 | actual_REAL17/rtmw/emergency_word | 315 | 94.92 | 5.079 | 0.96854 | 2.064 |
| rtmw-data-p0-tcn-u97-seed42 | diagnostic_dev/dwpose/composed_order | 86 | 100.00 | 0.000 | 1.00000 | 4.436 |
| rtmw-data-p0-tcn-u97-seed42 | diagnostic_dev/rtmw/composed_order | 85 | 97.65 | 0.662 | 0.98559 | 4.027 |
| rtmw-data-p0-tcn-u97-seed42 | diagnostic_test/dwpose/composed_order | 74 | 100.00 | 0.000 | 1.00000 | 2.354 |
| rtmw-data-p0-tcn-u97-seed42 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 2.078 |
| rtmw-data-p1-tcn-u97-seed42 | actual_REAL17/mediapipe/sentence | 3015 | 97.88 | 0.644 | 0.99508 | 2.222 |
| rtmw-data-p1-tcn-u97-seed42 | actual_REAL17/mediapipe/emergency_word | 315 | 89.84 | 10.159 | 0.93198 | 2.056 |
| rtmw-data-p1-tcn-u97-seed42 | actual_REAL17/dwpose/sentence | 3015 | 95.79 | 1.287 | 0.98882 | 2.116 |
| rtmw-data-p1-tcn-u97-seed42 | actual_REAL17/dwpose/emergency_word | 315 | 92.06 | 7.937 | 0.94049 | 2.020 |
| rtmw-data-p1-tcn-u97-seed42 | actual_REAL17/rtmw/sentence | 3015 | 98.11 | 0.573 | 0.99485 | 2.131 |
| rtmw-data-p1-tcn-u97-seed42 | actual_REAL17/rtmw/emergency_word | 315 | 94.60 | 5.397 | 0.96131 | 2.040 |
| rtmw-data-p1-tcn-u97-seed42 | diagnostic_dev/dwpose/composed_order | 86 | 98.84 | 0.328 | 0.99867 | 2.202 |
| rtmw-data-p1-tcn-u97-seed42 | diagnostic_dev/rtmw/composed_order | 85 | 96.47 | 0.993 | 0.98474 | 2.013 |
| rtmw-data-p1-tcn-u97-seed42 | diagnostic_test/dwpose/composed_order | 74 | 95.95 | 1.154 | 0.99384 | 2.048 |
| rtmw-data-p1-tcn-u97-seed42 | diagnostic_test/rtmw/composed_order | 76 | 93.42 | 1.866 | 0.99295 | 2.166 |
| rtmw-data-p2-tcn-u97-seed42 | actual_REAL17/mediapipe/sentence | 3015 | 88.69 | 3.720 | 0.96915 | 2.238 |
| rtmw-data-p2-tcn-u97-seed42 | actual_REAL17/mediapipe/emergency_word | 315 | 84.76 | 15.556 | 0.89623 | 2.195 |
| rtmw-data-p2-tcn-u97-seed42 | actual_REAL17/dwpose/sentence | 3015 | 96.92 | 0.975 | 0.98891 | 2.232 |
| rtmw-data-p2-tcn-u97-seed42 | actual_REAL17/dwpose/emergency_word | 315 | 93.97 | 6.032 | 0.94380 | 2.267 |
| rtmw-data-p2-tcn-u97-seed42 | actual_REAL17/rtmw/sentence | 3015 | 98.37 | 0.513 | 0.99294 | 2.074 |
| rtmw-data-p2-tcn-u97-seed42 | actual_REAL17/rtmw/emergency_word | 315 | 94.92 | 5.397 | 0.95118 | 2.098 |
| rtmw-data-p2-tcn-u97-seed42 | diagnostic_dev/dwpose/composed_order | 86 | 100.00 | 0.000 | 1.00000 | 2.038 |
| rtmw-data-p2-tcn-u97-seed42 | diagnostic_dev/rtmw/composed_order | 85 | 98.82 | 0.331 | 0.99671 | 2.040 |
| rtmw-data-p2-tcn-u97-seed42 | diagnostic_test/dwpose/composed_order | 74 | 98.65 | 0.385 | 0.99673 | 2.040 |
| rtmw-data-p2-tcn-u97-seed42 | diagnostic_test/rtmw/composed_order | 76 | 98.68 | 0.373 | 0.99580 | 2.114 |
| rtmw-data-p3-bilstm-u97-seed123 | actual_REAL17/mediapipe/sentence | 3015 | 97.91 | 0.633 | 0.99471 | 4.551 |
| rtmw-data-p3-bilstm-u97-seed123 | actual_REAL17/mediapipe/emergency_word | 315 | 96.19 | 3.810 | 0.96534 | 3.360 |
| rtmw-data-p3-bilstm-u97-seed123 | actual_REAL17/dwpose/sentence | 3015 | 95.69 | 1.378 | 0.98790 | 4.316 |
| rtmw-data-p3-bilstm-u97-seed123 | actual_REAL17/dwpose/emergency_word | 315 | 96.51 | 3.492 | 0.96394 | 3.280 |
| rtmw-data-p3-bilstm-u97-seed123 | actual_REAL17/rtmw/sentence | 3015 | 97.74 | 0.694 | 0.99425 | 4.376 |
| rtmw-data-p3-bilstm-u97-seed123 | actual_REAL17/rtmw/emergency_word | 315 | 97.46 | 2.540 | 0.97508 | 3.169 |
| rtmw-data-p3-bilstm-u97-seed123 | diagnostic_dev/dwpose/composed_order | 86 | 100.00 | 0.000 | 1.00000 | 4.615 |
| rtmw-data-p3-bilstm-u97-seed123 | diagnostic_dev/rtmw/composed_order | 85 | 98.82 | 0.331 | 0.98693 | 4.393 |
| rtmw-data-p3-bilstm-u97-seed123 | diagnostic_test/dwpose/composed_order | 74 | 100.00 | 0.000 | 1.00000 | 4.664 |
| rtmw-data-p3-bilstm-u97-seed123 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 4.845 |
| rtmw-data-p4-bilstm-u97-seed123 | actual_REAL17/mediapipe/sentence | 3015 | 98.01 | 0.623 | 0.99088 | 3.914 |
| rtmw-data-p4-bilstm-u97-seed123 | actual_REAL17/mediapipe/emergency_word | 315 | 94.60 | 5.397 | 0.95137 | 2.929 |
| rtmw-data-p4-bilstm-u97-seed123 | actual_REAL17/dwpose/sentence | 3015 | 96.78 | 1.016 | 0.98556 | 3.919 |
| rtmw-data-p4-bilstm-u97-seed123 | actual_REAL17/dwpose/emergency_word | 315 | 95.24 | 4.762 | 0.95636 | 3.078 |
| rtmw-data-p4-bilstm-u97-seed123 | actual_REAL17/rtmw/sentence | 3015 | 98.34 | 0.523 | 0.99086 | 3.877 |
| rtmw-data-p4-bilstm-u97-seed123 | actual_REAL17/rtmw/emergency_word | 315 | 96.83 | 3.175 | 0.97077 | 2.881 |
| rtmw-data-p4-bilstm-u97-seed123 | diagnostic_dev/dwpose/composed_order | 86 | 98.84 | 0.328 | 0.99778 | 4.526 |
| rtmw-data-p4-bilstm-u97-seed123 | diagnostic_dev/rtmw/composed_order | 85 | 98.82 | 0.331 | 0.98693 | 4.338 |
| rtmw-data-p4-bilstm-u97-seed123 | diagnostic_test/dwpose/composed_order | 74 | 100.00 | 0.000 | 1.00000 | 4.572 |
| rtmw-data-p4-bilstm-u97-seed123 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 4.526 |
| rtmw-data-p5-bilstm-u97-seed123 | actual_REAL17/mediapipe/sentence | 3015 | 97.74 | 0.714 | 0.99463 | 3.830 |
| rtmw-data-p5-bilstm-u97-seed123 | actual_REAL17/mediapipe/emergency_word | 315 | 94.92 | 5.079 | 0.95492 | 2.849 |
| rtmw-data-p5-bilstm-u97-seed123 | actual_REAL17/dwpose/sentence | 3015 | 96.05 | 1.267 | 0.98881 | 3.837 |
| rtmw-data-p5-bilstm-u97-seed123 | actual_REAL17/dwpose/emergency_word | 315 | 97.46 | 2.540 | 0.97774 | 2.842 |
| rtmw-data-p5-bilstm-u97-seed123 | actual_REAL17/rtmw/sentence | 3015 | 97.98 | 0.644 | 0.99481 | 3.842 |
| rtmw-data-p5-bilstm-u97-seed123 | actual_REAL17/rtmw/emergency_word | 315 | 97.78 | 2.222 | 0.98149 | 2.916 |
| rtmw-data-p5-bilstm-u97-seed123 | diagnostic_dev/dwpose/composed_order | 86 | 100.00 | 0.000 | 1.00000 | 4.499 |
| rtmw-data-p5-bilstm-u97-seed123 | diagnostic_dev/rtmw/composed_order | 85 | 98.82 | 0.331 | 0.98889 | 4.380 |
| rtmw-data-p5-bilstm-u97-seed123 | diagnostic_test/dwpose/composed_order | 74 | 98.65 | 0.385 | 1.00000 | 4.517 |
| rtmw-data-p5-bilstm-u97-seed123 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 4.491 |
| rtmw-data-p1-tcn-u97-seed2026 | actual_REAL17/mediapipe/sentence | 3015 | 98.41 | 0.503 | 0.99479 | 2.277 |
| rtmw-data-p1-tcn-u97-seed2026 | actual_REAL17/mediapipe/emergency_word | 315 | 94.92 | 5.079 | 0.97640 | 2.220 |
| rtmw-data-p1-tcn-u97-seed2026 | actual_REAL17/dwpose/sentence | 3015 | 97.65 | 0.784 | 0.98929 | 2.086 |
| rtmw-data-p1-tcn-u97-seed2026 | actual_REAL17/dwpose/emergency_word | 315 | 94.29 | 5.714 | 0.95440 | 2.063 |
| rtmw-data-p1-tcn-u97-seed2026 | actual_REAL17/rtmw/sentence | 3015 | 98.81 | 0.372 | 0.99579 | 2.042 |
| rtmw-data-p1-tcn-u97-seed2026 | actual_REAL17/rtmw/emergency_word | 315 | 94.60 | 5.397 | 0.95092 | 1.979 |
| rtmw-data-p1-tcn-u97-seed2026 | diagnostic_dev/dwpose/composed_order | 86 | 100.00 | 0.000 | 1.00000 | 4.421 |
| rtmw-data-p1-tcn-u97-seed2026 | diagnostic_dev/rtmw/composed_order | 85 | 100.00 | 0.000 | 1.00000 | 4.161 |
| rtmw-data-p1-tcn-u97-seed2026 | diagnostic_test/dwpose/composed_order | 74 | 100.00 | 0.000 | 1.00000 | 2.270 |
| rtmw-data-p1-tcn-u97-seed2026 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 2.239 |
| rtmw-data-p5-bilstm-u97-seed2026 | actual_REAL17/mediapipe/sentence | 3015 | 98.31 | 0.513 | 0.99588 | 3.970 |
| rtmw-data-p5-bilstm-u97-seed2026 | actual_REAL17/mediapipe/emergency_word | 315 | 97.78 | 2.222 | 0.98537 | 2.922 |
| rtmw-data-p5-bilstm-u97-seed2026 | actual_REAL17/dwpose/sentence | 3015 | 96.19 | 1.207 | 0.98748 | 3.947 |
| rtmw-data-p5-bilstm-u97-seed2026 | actual_REAL17/dwpose/emergency_word | 315 | 96.51 | 3.492 | 0.96737 | 2.945 |
| rtmw-data-p5-bilstm-u97-seed2026 | actual_REAL17/rtmw/sentence | 3015 | 98.08 | 0.593 | 0.99372 | 3.939 |
| rtmw-data-p5-bilstm-u97-seed2026 | actual_REAL17/rtmw/emergency_word | 315 | 98.41 | 1.587 | 0.98609 | 2.938 |
| rtmw-data-p5-bilstm-u97-seed2026 | diagnostic_dev/dwpose/composed_order | 86 | 98.84 | 0.328 | 0.99855 | 4.570 |
| rtmw-data-p5-bilstm-u97-seed2026 | diagnostic_dev/rtmw/composed_order | 85 | 98.82 | 0.331 | 0.99804 | 4.380 |
| rtmw-data-p5-bilstm-u97-seed2026 | diagnostic_test/dwpose/composed_order | 74 | 98.65 | 0.385 | 0.99020 | 4.625 |
| rtmw-data-p5-bilstm-u97-seed2026 | diagnostic_test/rtmw/composed_order | 76 | 100.00 | 0.000 | 1.00000 | 4.680 |

지연은 특징 입력→모델→greedy decode이며 영상 추출/네트워크/LLM 시간은 제외한다. 기존 기준 행은 이전 동일 GPU·Torch 환경 측정치이며 같은 시점의 지연 비교는 rtmw_followup_latency.json을 확인한다. MacroF1은 정답에 등장한 라벨 기준이다. 가중치·학습 원본은 Git에 올리지 않는다. 원격 추가 전 checkpoint SHA256·97라벨/E49지원·SDK 예측 일치·기존48개 보존을 검증한다.

## 원격 등록

완료·검증 모델 8개를 기존48개에 추가했다. `rtmw-followup`은 새 후보 전체, `rtmw-followup-candidate`는 아키텍처별 REAL08 선정 후보2개다. 기존 모델/프리셋과 release는 유지한다. SDK strict load·실제 고정 Test 예측 대조를 통과했고 원격 서버에 체크포인트와 자체 보정 프로필을 등록했다. hybrid는 미보정이다. 결과는 실제 신규 촬영 성능 보장을 뜻하지 않는다.

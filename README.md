# PEMFC의 6초 뒤 전압 및 점검 필요 여부 예측

Mao 자료로 학습·검증한 KNN 모델을 Liu 침수 기록에 적용해
6초 뒤 전압과 점검 필요 여부를 예측합니다.

## Google Colab 실행 방법

1. 저장소에서 `25011797박민솔_PEMFC_6s_submission.zip`를 다운로드합니다.
2. 압축을 풉니다.
3. Google Colab에서 파일 → 노트북 업로드를 선택해 노트북 `25011797박민솔_PEMFC_6s_submission.ipynb` 을 엽니다.
4. 왼쪽 파일 탭의 기본 작업 폴더 `/content`에
   `Mao_sensor_data.zip`과 `Liu_experimental_data.xlsx`를 업로드합니다.
   `Mao_sensor_data.zip`은 압축을 풀지 않습니다.
5. 런타임 → 모두 실행을 누릅니다.
6. 왼쪽 파일 탭에 생성된 `submission.csv`에서 예측값을,
   `external_by_record.csv`에서 기록별 평가 결과를 확인합니다.

## 데이터 출처

- Mao 원자료: https://data.mendeley.com/datasets/4sfyzcc39j/1 (CC BY 4.0)
- Liu 연구 부속 원자료: https://data.mendeley.com/datasets/m9m2gmcr6k/1 (CC BY-NC 3.0)

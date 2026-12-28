# 유튜브 댓글 감정 분석

유튜브 영상의 댓글을 모아 긍정, 중립, 부정으로 나누는 노트북입니다. 학부연구생 때 진행했습니다.

```mermaid
flowchart LR
  A[영상 ID 목록 CSV] --> B[1_collect_comments<br/>YouTube Data API]
  B --> C[youtube_comments.json]
  C --> D[2_sentiment_analysis<br/>라벨링, 학습, 예측]
  D --> E[결과 CSV / JSON]
```

## 방법

1. **수집**: 영상마다 댓글을 받아 좋아요가 많은 순서로 상위 N개를 저장합니다. 댓글이 막힌 영상이나 호출 한도 초과는 실패 목록에 따로 남깁니다.
2. **라벨링**: 사전 기반 분석기 VADER의 점수에 이모지, 이모티콘, 강조어, 부정어 보정을 더해 라벨을 붙입니다.
3. **학습**: TF-IDF와 로지스틱 회귀를 씁니다. 같은 영상의 댓글이 학습용과 평가용에 동시에 들어가지 않도록 영상 단위로 나눕니다.

## 실행

Google Colab 기준입니다. Google Cloud에서 YouTube Data API v3 키를 먼저 발급받아야 합니다.

1. `video_id` 열이 있는 `videos_with_dates.csv`를 `/content`에 올립니다.
2. `1_collect_comments.ipynb`의 `API_KEY`에 키를 넣고 실행합니다. **키를 넣은 채로 커밋하지 마세요.**
3. 만들어진 `/content/youtube_comments.json`으로 `2_sentiment_analysis.ipynb`를 실행합니다.

결과는 `/content/output`에 CSV와 JSON으로 저장됩니다.

## 한계

- 정답 라벨을 사람이 아니라 VADER가 붙였습니다. 그래서 평가 점수는 사람의 판단이 아니라 VADER를 얼마나 따라 하는지를 뜻합니다.
- VADER는 영어 사전이라 한국어 댓글에는 맞지 않습니다.
- 수집한 댓글과 평가 결과는 저장소에 없습니다.

다음에 한다면 댓글 일부에 직접 라벨을 붙여 평가용으로 쓰겠습니다.

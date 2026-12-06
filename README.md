# 📈 TrendXiv

**arXiv 논문 트렌드 예측** (arXiv Paper Trend Prediction)

> 새로 올라온 arXiv 논문이 **앞으로 일주일 동안 얼마나 주목받을지(낮음·중간·높음)를 예측해 본** 머신러닝 프로젝트입니다.

## 1. 소개

arXiv에는 매일 수많은 논문이 올라옵니다. 그중 어떤 논문이 주목받을지 미리 알 수 있다면, 읽을 논문을 고르는 데 도움이 될 것입니다.

## 2. 목표

논문의 특징과 분야 정보로 논문의 단기 주목도를 예측하고, 실제로 **미래의 논문에도 통하는지** 확인합니다.

## 3. 구현 과정

1. **데이터 수집**: arXiv 컴퓨터과학 논문 약 8만 건의 정보를 모으고(Python), 인용 수를 붙였습니다(Go, Semantic Scholar).
2. **예측 목표 정하기**: 오래된 논문일수록 인용이 쌓이는 문제를 피하려고, 분야별 7일 이동평균을 목표로 삼아 세 단계로 나눴습니다.
3. **분야 쏠림 보정**: AI처럼 원래 큰 분야의 논문이 무조건 유리해지지 않도록 분야 규모를 보정한 특징을 만들었습니다.
4. **탐색과 모델링**: PCA로 특징들의 구조를 살펴본 뒤, 의사결정나무·배깅·KNN·AdaBoost를 비교했습니다.
5. **미래 검증**: 과거 논문으로만 학습하고 가장 최근 한 달의 논문으로 시험했습니다.

## 4. 결과

![무작위 분할과 시간 기준 분할의 모델 성능 비교](outputs/figures/time_split_comparison.png)

- 의사결정나무 계열 모델이 논문의 주목도를 잘 분류했고, 배깅이 가장 좋았습니다.
- 과거 데이터로 학습해 미래 논문에 적용해도 성능이 크게 떨어지지 않았습니다.
- 분야 보정 특징으로 큰 분야에 쏠리는 효과를 줄였습니다.

## 5. 고찰

논문의 주목도는 하나의 요인보다 **"인기 분야 + 최신 + 정식 출판"처럼 여러 조건이 겹칠 때** 커졌고, 그래서 선형 모델보다 트리 모델이 잘 맞았습니다. 또 PCA에서 중요해 보이는 특징이 실제 예측에서는 중요하지 않을 수 있다는 것도 확인했습니다.

한계도 분명했습니다. 같은 모델로 2026년 5월 이후의 논문 증가 추세를 예측해 보니, 트리·거리 기반 모델은 학습 범위를 벗어난 값을 만들지 못해 예측선이 평평하게 멈췄습니다. 이를 통해 **분류를 잘하는 모델과 미래 추세를 내다보는 모델은 다르다**는 것을 배웠고, 추세 예측에는 시계열 모델이 필요하다는 것을 알게 되었습니다.

![학습 범위를 벗어나면 평평해지는 예측선](outputs/figures/may_trend_class_models.png)

<details>
<summary>실행 방법</summary>

```bash
cd src/merge && go run merge_citations.go && cd ../..   # .env에 Semantic Scholar API 키 필요
python src/preprocess/preprocess.py
python src/analysis/pca_analysis.py
python src/analysis/final_model.py
python src/analysis/time_split_model.py
```
</details>

📄 [docs/](docs/) · [발표 자료](presentation/presentation_final.pdf) · 도구: Python (Pandas, scikit-learn), Go · CC BY-NC 4.0

## 참고문헌

- arXiv.org. *arXiv API User's Manual*. https://arxiv.org/help/api/index
- Allen Institute for AI. *Semantic Scholar Academic Graph API*. https://www.semanticscholar.org/product/api
- Tan, P. N., Steinbach, M., & Kumar, V. (2018). *Introduction to Data Mining* (2nd ed.). Pearson.
- Pedregosa, F. et al. (2011). Scikit-learn: Machine learning in Python. *JMLR*, 12, 2825–2830.

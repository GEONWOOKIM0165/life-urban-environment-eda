# 우리 삶에 중요한 도시환경은 무엇일까?

### What Urban Environmental Factors Matter Most in Our Lives?

전국 229개 시군구의 공원·의료·교육·문화 인프라가 삶의 질 지표에 어떤 영향을 미치는지 분석한 EDA 프로젝트입니다.

*An EDA project on how park, healthcare, education, and culture infrastructure across Korea's 229 districts relates to quality-of-life indicators.*

**참여자(Contributors):** 한은결, **김건우(Me)**, 박성원, 양주원

📑 [발표 자료 (PDF, 25쪽)](24_2_DSL_EDA_%EB%8F%84%EC%8B%9C%ED%99%98%EA%B2%BD.pdf) · 📂 [분석 코드](code) · 📊 [데이터셋](dataset)

발표 자료는 당시 원본 그대로이고, 이후 확인한 내용은 이 README에 반영했습니다.

---

## 1. 프로젝트 주제 및 목적

우리나라의 도시환경은 다른 나라에 비해 열악하고, 국내 지역 간 격차도 큽니다. 도시환경 개선 논의가 활발해진 지금, 우리 삶에 실제로 영향을 미치는 도시환경 요소가 무엇인지 확인해 정책에 시사점을 주고자 한 프로젝트입니다.

*Korea's urban environments lag behind those of comparable countries, and the gaps between regions inside Korea are wide. We wanted to know which parts of the urban environment actually matter for people's lives, so that public spending on urban improvement can be aimed at the things that do.*

## 2. 데이터 전처리

도시환경을 **녹지환경, 의료시설, 교육환경, 문화시설** 네 영역으로 나누어 살펴보았습니다. 전국도시공원정보 표준데이터, 의료기관별 상세정보 서비스, 고등교육기관 주소록, 지역문화재단 데이터 등을 사용했고 모두 시군구 단위로 집계했습니다. 종속변수로는 신혼부부 수, 1인당 GRDP, 삶의 만족도, 자살률을 사용했으며,

*We split the urban environment into four areas: green space, healthcare, education, and culture. The sources were the National Urban Park Information Standard Database, the medical institution detail service, the higher-education directory, and regional culture foundation data, all aggregated to the district level. The dependent variables were the number of newlywed couples, GRDP per capita, life satisfaction, and the suicide rate. For the final analysis everything was merged into one dataset.*

### 데이터 출처

| 영역 | 데이터셋 | 출처 |
|---|---|---|
| 녹지 | 전국도시공원정보 표준데이터 | [공공데이터포털](https://www.data.go.kr) |
| 의료 | 의료기관별 상세정보 서비스 | [보건의료빅데이터개방시스템](https://opendata.hira.or.kr) |
| 교육 | 고등교육기관 / 유·초·중등교육기관 주소록, 전국 학원 수 | [KOSIS](https://kosis.kr), [교육정보 개방포털](https://open.neis.go.kr) |
| 문화 | 박물관·미술관·공공도서관·지역문화재단 | [문화빅데이터플랫폼](https://www.bigdata-culture.kr) |

## 3. 분석 방법 및 결과

시군구별 현황을 파악하기 위해 네 영역의 데이터를 시각화했습니다. 도시환경을 다루는 만큼 지도 시각화에 초점을 맞췄습니다. 종속변수에 미치는 영향을 보기 전에 독립변수 수를 줄이려고 LightGBM으로 feature importance를 계산했고, 영향의 방향(양/음)까지 확인하려고 SHAP value를 함께 사용했습니다. 그 후 상위 5개 변수로 다중선형회귀를 실시했습니다.

공원 수만 신혼부부 수와 통계적으로 유의한 양의 관계를 보였습니다 (t = 7.96, p < 0.001). 나머지 네 변수는 유의하지 않았습니다. 모형의 조정 결정계수는 0.235였고, 표본은 전국 229개 시군구입니다. 다만 독립변수의 결측치는 평균으로 채웠습니다 — 특히 공원 지정고시 연도는 229곳 중 28곳이 비어 있습니다. 종속변수는 MinMax 스케일링 후 로그 변환한 값입니다.

*We mapped each of the four areas by district, then used LightGBM feature importance to cut the number of independent variables and SHAP values to check whether each influence was positive or negative. The top five variables went into a multiple linear regression.*

***Only the number of parks showed a statistically significant positive association with the number of newlywed couples*** *(t = 7.96, p < 0.001); the other four variables were not significant. The model's adjusted R² was 0.235 across 229 districts. The dependent variable was min-max scaled and log-transformed.*

> 정규성 등 회귀 가정을 충족한 종속변수는 신혼부부 수 하나뿐이었습니다. 나머지 종속변수는 LightGBM 변수 중요도만 확인했고, SHAP 해석은 신혼부부 수와 1인당 GRDP에 대해서만 수행했습니다.
>
> *Only one dependent variable — the number of newlywed couples — passed the regression assumptions. The rest got LightGBM feature importance; SHAP was run for newlywed couples and GRDP per capita.*

## 4. 결론

삶의 만족도, 자살률, 신혼부부 수 모두에서 feature importance가 가장 높은 변수는 공원의 평균 지정고시 연도였습니다. 실제 조성 시점이 아니라 도시계획시설로 고시된 시점이라는 점은 해석할 때 감안해야 합니다. 반면 도서관 수, 박물관 수, 미술관 수 같은 문화시설은 어느 종속변수에서도 중요도가 낮았습니다. 효과가 없다기보다 모형이 이 변수들을 거의 쓰지 않았다는 뜻입니다. 시설별 지도 시각화 결과, 비교적 고르게 분포된 공원과 달리 의료시설과 문화시설은 수도권에 크게 쏠려 있었습니다.

*For life satisfaction, the suicide rate, and newlywed couples alike, the top feature was the average year the parks were formally designated — a planning date, not a construction date. Cultural facilities — libraries, museums, galleries — barely moved any of them. The maps tell the clearest story: parks are spread fairly evenly across the country, while healthcare and cultural facilities cluster heavily in the Seoul metropolitan area.*

## 5. 한계

독립변수의 기준 연도가 영역별로 달랐습니다 (공원 2024년, 교육기관 2023년, 의료시설 2015~2023년). 종속변수도 삶의 만족도는 2019년, 자살률은 2022년 자료여서 시점 정합성에 한계가 있습니다. 또한 거의 모든 컬럼이 정규성을 만족하지 못해 분석 방법에 제약이 있었습니다. 도시환경에만 집중하다 보니 인구학적 특성을 거의 다루지 못한 점도 설명력을 제한했습니다.

*The reference years differ by area — parks are 2024, education 2023, healthcare 2015–2023 — and the dependent variables are not aligned either (life satisfaction is 2019, suicide rate 2022). Almost none of the columns satisfied normality, which limited our choice of methods. And by looking only at the urban environment we left demographics out almost entirely, which caps how much the models can explain.*

## 6. 추가로 하면 좋을 분석

인구 구조, 가구 규모, 순이동 같은 인구학적 변수를 통제하고 공원 효과가 얼마나 남는지 확인해 보는 것이 다음 단계입니다.

*The obvious next step is to add demographic controls — age structure, household size, and net migration — and check how much of the park effect survives.*

---

## 저장소 구조

```
.
├── code/                          # 영역별 분석 노트북 5개
│   ├── 도시환경_공원_코드.ipynb
│   ├── 도시환경_교육시설_코드.ipynb
│   ├── 도시환경_문화시설_코드.ipynb
│   ├── 도시환경_의료시설_코드.ipynb
│   └── 도시환경_종속변수_코드.ipynb   # LightGBM · SHAP · 다중회귀
├── dataset/                       # 병합 결과 및 종속변수 데이터
└── 24_2_DSL_EDA_도시환경.pdf        # 발표 자료 (25쪽)
```

## 실행

```bash
pip install -r requirements.txt
jupyter notebook code/
```

> 노트북 대부분은 Google Colab에서 작성되었고 원본 데이터는 각 기관에서 직접 내려받아야 합니다. `dataset/`에는 병합 최종본과 종속변수 원본만 들어 있고, 각 노트북이 읽는 인구·주소록·시설 원본 수십 개는 용량 때문에 빼 두었습니다. 그래서 클론 직후 전체 재현은 되지 않습니다. 재현하려면 위 출처에서 원본을 받아 `dataset/`에 넣고 노트북의 경로를 맞춰 주세요.

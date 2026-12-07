# 📊 대시보드 바로가기

**[건강수명·만성질환 분석 대시보드 열기](index.html)** · [HTML 파일 직접 보기](https://github.com/HSC-Class01/Sy_Chronic-Disease-Lifestyle-Risk-Factor-and-Healthy-Life-Expectancy-Change-Analysis-Agent/blob/main/index.html)

> 대시보드는 저장소 최상위 폴더의 `index.html`에 있습니다. GitHub Pages를 켜면 웹사이트 주소로도 공개할 수 있습니다.

---

# 만성질환·생활습관 위험요인과 건강수명 변화 분석 에이전트
## 보건·의료 데이터 분석 보고서

**작성자:** 박서연  
**보고서 유형:** 프로젝트 기획 및 예비 데이터 탐색  
**범위:** 국가별·연도별 생활습관 위험요인·만성질환 지표와 기대수명·건강수명(HALE)의 관계

> 이 문서는 공개 기관의 최신 요약 통계를 바탕으로 분석 필요성과 설계를 정리한 예비 보고서다. 국가별 원자료를 직접 결합해 통계 분석한 결과는 아니며, 아래 그래프는 WHO가 보고한 글로벌 집계값을 시각화한 것이다.

## 1. 요약

본 프로젝트는 비만, 흡연, 음주 등 생활습관 위험요인과 심혈관질환·당뇨병 등 만성질환 지표의 국가별·연도별 변화가 기대수명 및 건강수명(HALE)의 추이와 어떻게 연결되는지 공공데이터로 탐색하는 분석 에이전트를 설계한다.

WHO의 최신 글로벌 추정치에 따르면 2023년 세계 기대수명은 73.3년으로 2019년의 73.4년에 근접했지만, HALE은 2023년 62.8년으로 2019년보다 0.4년 낮았다. WHO는 비감염성 질환(NCD)이 2023년 전 세계 사망의 74%를 차지했다고 보고한다. 이는 수명뿐 아니라 건강한 상태로 보내는 기간을 함께 살펴볼 필요성을 보여준다. [WHO Global Health Estimates](https://www.who.int/data/gho/data/themes/mortality-and-global-health-estimates/ghe-life-expectancy-and-healthy-life-expectancy)

## 2. 연구 배경과 목적

만성질환은 사망과 장애 부담의 중요한 원인이다. 흡연, 유해한 음주, 신체활동 부족, 건강하지 않은 식생활 같은 행동 위험요인과 비만 등 대사 위험요인은 NCD와 관련된다. 다만 국가 수준의 통계에는 인구 고령화, 소득, 의료 접근성, 정책, 진단·보고 체계 등 여러 요인이 함께 반영되므로, 관찰된 상관관계를 곧바로 인과관계로 해석해서는 안 된다. [WHO NCD Fact Sheet](https://www.who.int/news-room/fact-sheets/detail/noncommunicable-diseases)

**목표**
1. 국가·연도별 위험요인, 만성질환, 기대수명 및 HALE 지표를 수집한다.
2. 정의·단위·연령 기준을 맞추고 결측 및 자료 품질을 확인한다.
3. 시계열과 국가 간 비교, 산점도 및 상관 분석으로 관계를 탐색한다.
4. 분석 결과와 출처·한계를 함께 제시하는 에이전트 보고서 구조를 만든다.

## 3. 연구 질문

- 국가별 비만율, 흡연율, 음주 관련 지표는 연도에 따라 어떻게 변했는가?
- 심혈관질환·당뇨병 유병률 또는 사망률 변화는 기대수명·HALE 변화와 어떤 연관성을 보이는가?
- 기대수명과 HALE의 변화는 같은 방향과 크기로 나타나는가?
- 국가·기간·성별을 달리해도 관찰된 패턴이 유지되는가?

## 4. 분석 지표

| 영역 | 후보 지표 | 확인할 점 |
|---|---|---|
| 생활습관 위험요인 | 비만율, 흡연율, 음주 관련 지표 | 연령·성별, 측정/자가보고 여부, 단위 |
| 만성질환 | 심혈관질환·당뇨병 유병률 또는 사망률 | 유병률과 사망률 구분, 연령표준화 여부 |
| 건강 결과 | 기대수명, HALE | 출생 시 기준, 성별, 연도 및 추정 방법 |
| 맥락·보정 변수 | 연령 구조, 소득, 의료 접근성 등 | 국가 간 비교 가능성과 자료 가용성 |

유병률과 사망률, 조율과 연령표준화율은 서로 다른 개념이므로 혼합하지 않는다. 같은 지표라도 출처별 정의가 다르면 메타데이터를 확인한 후 별도로 분석한다.

## 5. 데이터 출처

- **WHO Global Health Observatory / Global Health Estimates:** NCD 위험요인, 질병 부담, 기대수명 및 HALE. WHO는 국가·지역별 건강 결과 시계열과 다운로드 자료를 제공한다. [GHO](https://www.who.int/data/gho) · [Global Health Estimates](https://www.who.int/data/global-health-estimates)
- **Our World in Data:** 기대수명, 사망 원인, 영양 및 위험요인 관련 공개 자료. 각 차트의 원자료와 정의를 확인한다. [Our World in Data](https://ourworldindata.org)
- **OECD Health Statistics / Data Explorer:** 회원국의 흡연·음주·비만 등 위험요인과 건강 통계. 측정 방식 및 국가별 출처 차이를 점검한다. [OECD Data Explorer—Risk factors](https://data-explorer.oecd.org)
- **한국보건사회연구원(KIHASA):** 국내 건강증진 및 만성질환 관리 정책·연구 자료로 국내 맥락을 보완한다. [KIHASA](https://www.kihasa.re.kr)

## 6. 예비 그래프: 글로벌 기대수명과 HALE

![WHO 글로벌 기대수명 및 HALE 비교](report_assets/who_global_trends.svg)

그래프는 WHO가 보고한 2019년과 2023년 글로벌 집계값을 비교한다. 2019년 기대수명은 73.4년, HALE은 63.2년이며, 2023년은 각각 73.3년과 62.8년이다. HALE 2019 값은 WHO가 2023년 HALE이 2019년보다 0.4년 낮다고 보고한 수치에서 산출했다. 이는 글로벌 요약 비교이며 국가별 원자료 분석을 대신하지 않는다. [WHO 추세 요약](https://www.who.int/data/gho/data/themes/mortality-and-global-health-estimates/ghe-life-expectancy-and-healthy-life-expectancy)

## 7. 분석 설계와 그래프 계획

1. **자료 수집:** 기관별 데이터와 메타데이터를 확보하고 국가 코드·연도 형식을 표준화한다.
2. **정제:** 중복, 결측, 단위, 조사 기준과 추정치 여부를 점검한다. 결측을 임의로 0으로 대체하지 않는다.
3. **기술통계:** 국가·연도별 수준과 변화량을 요약한다.
4. **시계열 그래프:** 국가별 위험요인과 건강 결과 추세를 각각 표시한다. 서로 다른 단위는 별도 패널로 표현한다.
5. **산점도·연관성:** 같은 국가·연도 관측을 결합해 관계를 탐색한다. 반복 관측과 국가 간 차이를 고려한다.
6. **민감도 점검:** 기간, 국가 범위, 성별, 지표 정의를 바꿔 결과가 얼마나 달라지는지 확인한다.
7. **보고:** 표본 수, 결측, 출처, 분석 방법 및 해석상 한계를 함께 제시한다.

## 8. 에이전트 기능 제안

- 질문에서 국가·기간·지표를 추출하고 필요한 조건을 확인한다.
- 지표 정의, 단위, 출처와 최신 관측 연도를 명시한다.
- 추세 그래프, 비교표, 산점도 및 요약 통계를 생성한다.
- 자료가 부족하거나 정의가 맞지 않으면 분석을 보류하거나 경고한다.
- 요약 문장에 데이터 출처와 분석 근거를 연결한다.
- 상관관계와 인과관계를 구분하고 가능한 교란 요인을 함께 설명한다.

## 9. 한계 및 품질 관리

- 국가 수준의 결과를 개인 수준의 관계로 일반화하지 않는다.
- 연령 구조, 경제 여건, 의료 접근성, 정책 및 진단 체계가 결과에 영향을 줄 수 있다.
- 기관·국가별 측정 방법, 연령 기준, 표준화 방식과 자료 갱신 주기가 다를 수 있다.
- 최신 연도 자료는 추정치이거나 미수록일 수 있다.
- 관찰 자료의 상관 분석만으로 특정 위험요인이 건강수명 변화를 일으켰다고 단정할 수 없다.

## 10. 다음 단계

1. 분석 대상 국가와 기간을 확정한다.
2. 핵심 지표의 정의·단위·원자료를 확인한다.
3. 실제 국가·연도별 자료를 수집·정제하고 시계열 및 연관성 분석을 수행한다.
4. 예비 그래프를 실제 분석 결과 그래프로 교체하고 검토한다.

## 참고 출처

- WHO, [Global Health Estimates](https://www.who.int/data/global-health-estimates)
- WHO, [Life expectancy and life tables](https://www.who.int/data/gho/data/themes/mortality-and-global-health-estimates/ghe-life-expectancy-and-healthy-life-expectancy)
- WHO, [Noncommunicable diseases](https://www.who.int/news-room/fact-sheets/detail/noncommunicable-diseases)
- OECD, [Data Explorer](https://data-explorer.oecd.org)
- Our World in Data, [ourworldindata.org](https://ourworldindata.org)
- KIHASA, [kihasa.re.kr](https://www.kihasa.re.kr)

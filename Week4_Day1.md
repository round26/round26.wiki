Peer Session - Week4_Day1
====

## 목차
- [회의 일자](#회의-일자)
- [조 이름](#조-이름)
- [팀원 (전원 참석)](#팀원-전원-참석)
- [피어 세션 토론](#피어-세션-토론)
	- [Kaggle (김현욱님)](#kaggle-김현욱님)
	- [수업 발표 (김현욱님)](#수업-발표-김현욱님)
	- [데이터 셋 분석](#데이터-셋-분석)
		- [라벨링](#라벨링)
		- [모델 분리](#모델-분리)
		- [불균형 데이터](#불균형-데이터)

---

## 회의 일자
- 08월 23일

## 조 이름
- Round 26

## 팀원 (전원 참석)
- 고재욱_T2006 (목)
- 김다인_T2020 (수) 
- 김현욱_T2069 (월)
- 문석암_T2075 (금)
- 이기성_T2149 (송구,,)
- 이예빈_T2165 (화)

## 피어 세션 토론



### Kaggle (김현욱님)
[PPT링크](https://docs.google.com/presentation/d/1ZMrTBGD-4m-Ur9hM1AZJctrdkNjvpXNV/edit?usp=sharing&ouid=105006014825024927326&rtpof=true&sd=true)

### 수업 발표 (김현욱님)
[PPT링크](https://docs.google.com/presentation/d/11VxGpOV6QM9xRkG77j3523D6eXMTSsNY/edit?usp=sharing&ouid=105006014825024927326&rtpof=true&sd=true)

### 데이터 셋 분석

#### 라벨링
- 파일 경로/이름에서 미리 가져와서 label 파일 만드는 것도 좋을듯
- pseudo labeling

#### 모델 분리
- 3가지 모델 분리
- 성별, 나이, 마스크 착용
- sequential한 방법: 마스크 착용 여부 판단 -> 나이/성별

#### 불균형 데이터
- kaggle 데이터에서 Asian만 가져와서 사용
Peer Session - Week4_Day4
====

## 목차

- [회의 일자](#회의-일자)
- [조 이름](#조-이름)
- [팀원 (전원 참석)](#팀원-전원-참석)
- [피어 세션 토론](#피어-세션-토론)
	- [수업 발표](#수업-발표)
	- [예빈님의 베이스라인 코드리뷰](#예빈님의-베이스라인-코드리뷰)
	- [Github To Do 정리 (preprocessing)](#github-to-do-정리-preprocessing)
	- [데이터 전처리 (도메인 지식)](#데이터-전처리-도메인-지식)
		- [마스크 분류 모델](#마스크-분류-모델)
	- [얼굴의 구성요소를 확인하는?](#얼굴의-구성요소를-확인하는)
	- [이슈 사항](#이슈-사항)


---

## 회의 일자
- 08월 26일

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

### 수업 발표
[PPT 링크](https://docs.google.com/presentation/d/1IwYKNNYopXpmeuEsEi1CqeJZNfgAIGYO/edit?usp=sharing&ouid=106964472310924055537&rtpof=true&sd=true)

### 예빈님의 베이스라인 코드리뷰


### Github To Do 정리 (preprocessing)
[Github Link](https://github.com/boostcampaitech2/image-classification-level1-26/projects/1)

### 데이터 전처리 (도메인 지식)


#### 마스크 분류 모델

- 얼굴 인식 기반 Crop


- center crop
    - 모든 마스크 대상이 중앙이 아님

- Gray scale
    - 마스크의 색상에 영향을 덜 받기 위함

- 배경 제거
    - 생각보다 코드 많음 (Image background remove python)

- diagonal mask
    - 대각선을 기준으로 이미지 clipping

- Test dataset에 배경이 Train 보다 다양한 듯..?


### 얼굴의 구성요소를 확인하는?
- 눈,코,입,턱

### 이슈 사항
- Train Dataset 과 Test Dataset이 좀 많이 다른 것 같다.
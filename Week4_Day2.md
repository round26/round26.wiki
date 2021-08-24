Peer Session - Week4_Day2
====

## 목차
- [회의 일자](#-----)
- [조 이름](#----)
- [팀원 (전원 참석)](#----------)
- [피어 세션 토론](#--------)
  * [수업 발표 (이예빈 캠퍼)](#--------------)
  * [Image Classification TO DO list](#image-classification-to-do-list)
  * [Result](#result)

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

### 수업 발표 (이예빈 캠퍼)
- [PPT 링크](https://docs.google.com/presentation/d/1BF9B_4Izu5w0N9SvQZ6VNeTZzeqVOuEE/edit?usp=sharing&ouid=100911635963708331275&rtpof=true&sd=true)

### Image Classification TO DO list

- base model: ResNet, UNet, VGG, CNN
- label Ensemble (Age/Gender & mask)
- kaggle data 추가

### Result
- randomrotation + (torchvision)resnet18 & VGG16 + 50 epoch -> overfitting
- randomrotation, normalize + light VGG + 50 -> underfitting (epoch5 이후 업데이트X)  

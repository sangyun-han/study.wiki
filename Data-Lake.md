# 빅데이터 with V3
- volume(용량)
- variety(다양성)
- velocity(속도)
+a : veracity(정확성, 진실성) 


GIGO(Garbage In Garbage Out)
고급 분석이나 인공지능에서는 안 좋은 결과가 나왔을 때 이상한 데이터 때문인지, 이상한 모델 때문인지 알기 힘들다.

## 데이터의 유형
- 정형 데이터 : (Raw data + Cleansed Data) RDBMS & NoSQL 내에 저장할 수 있는 형식
- 반정형 데이터 : JSON, XML 같이 태그나 지시자를 포함하는 계층 구조의 데이터.(self-describing structure)
- 비정형 데이터 : 이외 나머지 것들(동영상, 이미지 등등)

# 데이터의 중앙집중화
엔터프라이즈 데이터가 분산되어 있다. 개별 애플리케이션 또는 각각의 조직이 대량의 데이터를 자체 보유. 
=> 한 곳으로 모아 분석, BI

## Data Warehouse
- 비운영용 데이터, 비즈니스 데이터 저장소
- 한층 정제 및 변형된 데이터 (ETL: 추출(Extract), 변환(Transform), 적재(Load) )


## Data Lake
원본 데이터를 획득, 처리, 분석, 전달하는 거대한 전사적 저장소
- 셀프 서비스
- 미래 지향적인 데이터 저장소
- 원형 데이터과 목적에 맞는 다양한 모델링



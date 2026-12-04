### Sample Data: Ecommerce Data

## Dev Tools 활용
- kibana 없이 Elastic search만으로 데이터베이스 역할을 함
- GET, POST, PUT, DELETE

# 1. Sample index search
GET kibana_sample_data_ecommerce/_search

# 2. 새로운 index 생성
PUT my-first-index

# 3. 문서 삽입
POST my-first-index/_doc {
    "name" : "natalie",
    "role" : "Data Engineer",
    "time" : "2025-06-28T13:00:00"
}

# 4. 문서 검색
GET my-first-index/_search

## Logstash로 데이터 수집

# Cloud Computing vs Serverless
<img width="606" height="233" alt="image" src="https://github.com/user-attachments/assets/1ec78236-4084-4fc0-b110-0b54da3fa4ad" />
- EC2에 Python을 설치해서 Pandas로 데이터를 분석하는 것도 cloud computing임!
- 근데 이제 EC2는 내가 instance type을 결정하고 실행하고 종료하는 등의 관리를 해야 한다는 점이 불편하다!
- Athena에서는 그런 인프라 관리를 AWS가 담당함! + Serverless에서도 server는 당연히 존재함. 그렇지만 사용자가 그 서버를 직접 관리할 필요가 없기 때문에, serverless라고 부르는 것!


# S3
- Storage: 실제 데이터가 어디에 있는가?

# Parquet
- file format (column-oriented file format)
- CSV: row-based storage (데이터가 행 단위로 저장)
```
[1, Amy,   25, 100]
[2, Bob,   30, 200]
[3, Chris, 35, 300]
```
- Parquet: column-based storage
```
ID       [1, 2, 3]
Name     [Amy, Bob, Chris]
Age      [25, 30, 35]
Revenue  [100, 200, 300]
```
- 이게 왜 좋은가? 예를 들어서, 우리가 밑에 쿼리를 실행 해본다고 하자:
```
SELECT AVG(revenue)
FROM customers;
```
이 경우에 필요한건 revenue column 하나 뿐임!! 근데 CSV로 되어있으면 모든 행, 모든 열을 다 읽고 revenue를 계산해야함. 근데 Parquet의 경우 ID, Name, Age는 skip하고 revenue column만 read하면 됨. -- 이거를 column pruning이라고 함! 가지치기 해서 필요한 것만 읽는다!

Parquet의 장점:
- Disk I/O 감소
- Data transfer 감소 (Data transfer란? 서로 다른 위치 사이에서 얼마나 많은 데이터가 이동하느냐)
- Query performance 향상
- Athena의 데이터 스캔 비용 절감
- 같은 유형의 데이터가 모여 있어 압축 효율 향상

# Partitioning: 필요한 데이터 구간만 읽기
- Storage I/O를 줄인다!

# Incremental processing: 새로 들어오거나 변경된 데이터 위주로 처리하기

# AWS Glue
- Serverless Data Integration Service
- 데이터 탐색, metadata 관리, ETL 작업 등을 지원하는 서비스
  
## Glue Data Catalog
- Metadata management - 어떤 파일이 어떤 column과 data type이 있는가?
- 데이터에 대한 정보를 저장하는 곳
- Centralized metadata repository
- Table name, schema, data types, S3 location,
  partitions 등의 정보를 관리
- Athena가 S3 데이터를 SQL로 조회할 때 사용
  
예를 들어서, 우리가 S3 파일을 밑에처럼 저장했다고 생각해보자:
```
s3://saeah-bucket/
    └── orders/
        ├── part-001.parquet
        ├── part-002.parquet
        └── part-003.parquet
```
근데 Athena에서 갑자기 `SELECT AVG(revenue) FROM orders;` 하면, Athena는 어떻게 orders라는게 저 S3 경로에 있다는 걸 알지? revenue라는 column이 존재한다는 건 어떻게 알지? --- 이럴 때 사용하는 것이 Glue Data Catalog!


## Glue Crawler
- Schema 자동 탐색 - what does the data look like?
- Automatically discovers data schemas and partitions
- 데이터 소스를 탐색하여 Glue Data Catalog에
  metadata를 등록하거나 업데이트
- 직접 schema를 정의할 경우 필수는 아님
- 우리가 매번 column이름 하고 data type을 일일이 data catalog에 등록해줘야 하냐? -> Nope! 그걸 자동화 해주는게 crawler임!
```
         S3 Bucket
             │
             ▼
       Glue Crawler
      ┌──────────────┐
      │ Inspect files│
      │ Infer schema │
      │ Find partitions
      └──────────────┘
             │
             ▼
    Glue Data Catalog
             │
             ▼
           Athena
```
Crawler는 파일을 탐색 + schema와 partition 등을 추론해서 data catalog에 테이블을 등록하거나 업데이트함! 자동 추론이 항상 정확하다는 보장은 없음. 또, 데이터 구조를 이미 잘 알고 있다면 직접 CREATE TABLE을 사용해서 등록할 수도 있음! Crawler는 필수가 아니다!

## Glue ETL Jobs
- 여기서는 Glue가 실제로 데이터 처리 및 변환까지 함! - How do we transform the data?
- Serverless ETL execution
- PySpark 등을 이용한 대규모 분산 데이터 처리
- Data cleaning, transformation, validation 등의
  반복적인 작업을 자동화
- 예를 들어서 TEA에 매일 새로운 전력 가격 데이터가 들어온다고 가정
  - 근데 이 데이터에 중복도 있고, missing value도 있고, timestamp 형식도 제각각이라고 볼때.
  - ```
            S3 Raw Data
             │
             ▼
       AWS Glue Job
   ┌──────────────────────┐
   │ Read raw data        │
   │ Remove duplicates    │
   │ Standardize formats  │
   │ Validate data        │
   │ Convert to Parquet   │
   └──────────────────────┘
             │
             ▼
       S3 Cleaned Data
  ```
  이런 ETL 작업을 PySpark 등으로 작성해서 AWS에서 실행할 수 있는것!
  - 별도의 Spark cluster를 직접 구축할 필요가 없음
  - 대규모 데이터 분산 처리 가능
  - 반복적인 ETL 작업 자동화 가능
  - Worker 개수와 종류 등을 설정할 수 있음

## Glue Interactive Sessions
- 대화형 Spark 개발 환경 - How do we develop and test our ETL code?
- 이거는 Lab 9에서 사용했던것! G.1X worker 두 개 설정한 것!
- Interactive development environment for Spark
- AWS에서 실행되는 Spark runtime을 이용하여
  ETL 코드를 개발하고 테스트
- Server infrastructure를 직접 관리할 필요가 없음
- ETL job 전체를 작성하고 실행한 뒤 결과를 확인하는 대신, 코드를 부분적으로 실행하면서 개발하고 디버깅할 수 있는 환경.

# Athena
- Amazon Athena: S3에 저장된 데이터를 SQL로 분석할 수 있게 해주는 serverless query service.
- Query execution을 해준다!
- 왜 사용? Python으로 파일들을 다운로드 해서 pandas를 불러오고 계산 할 수도 있음! 그렇지만 Athena를 사용하면 좋은게, 테이블을 정의해 둔 후 바로 SQL 실행 가능!
- Serverless이기 때문에 내가 직접 EC2 instance를 만들거나 서버를 관리할 필요가 없음.
- 그러니까, S3는 Cloud에 우리가 데이터를 저장할 때 ... 파일들을 두는 storage이고. 근데, 우리가 이걸 이렇게 저장해놔도, 분석을 할 때마다 데이터를 다운로드 해야한다면 뭐... 그래도 이점이 있긴 할테지만 , 대규모 데이터를 분석한다고 하면 local computer에 무리가 가는건 같으니까 이런... Athena가 나온거!!! 그래서 로컬에서 코드를 짜지만 run하면 실행은 serverless로 되는! 로컬 컴퓨터의 computing resource를 쓰지 않고 cloud에서 실행하는것! The query is executed in the cloud! --- 좀 더 기술적으로 말하면 이거를 offloading computation to the cloud라고 한다

  
# dbt 
- dbt = data build tool. 이미 database, data lake등에 저장된 raw data를 분석에 사용할 수 있는 신뢰할 만한 데이터로 변환, 테스트, 문서화 하는 도구
- 일반적으로 ETL/ELT 과정에서 주로 transformation (T)를 담당
<img width="716" height="629" alt="image" src="https://github.com/user-attachments/assets/81cc2de7-eea4-4956-8da5-051be8ba7368" />
- 여기서 중요한 것은 dbt자체가 database도 아니고, query engine도 아니라는 것! dbt는 SQL transformation을 모듈화하고, 모델 간 의존성, 데이터 품질 검사, 문서화를 관리해 주는 역할.

그러면 여기서 궁금한 것: 왜 SQL을 바로 쓰지 않고 dbt를 사용하게 되었을까?
- 내가 AT&T에서 일했을 때 생각해보면: Pricing analyst들이 각자 자기만의 보고서를 만들고 있었음. 만약에 revenue를 계산하는 방식이 조금씩 달랐다면? report가 살짝씩 number가 달라질 수도 있지. 그렇지만? dbt를 사용하게 되면 validate data를 consistent하게 할 수 있다!
<img width="726" height="350" alt="image" src="https://github.com/user-attachments/assets/930b32ae-bade-4170-9009-067ed69fe0a3" />
사실 이 거를 dbt없이도 동일한 시스템을 만들 수 있기는 하지만, dbt를 사용하면 더더욱 체계적으로 관리하기 쉬워짐.
<img width="625" height="258" alt="image" src="https://github.com/user-attachments/assets/6030cdd5-853d-4bad-ad92-88b61d587bb2" />
어떻게 보면 software engineering의 좋은 개발 방식을 SQL과 데이터 분석에 적용하는 도구라고 생각하면됨!!

왜 dbt on Athena인가? -> dbt 프로젝트가 Athena를 SQL 실행 엔진으로 사용하기 때문! 아마 TEA에서는 dbt on Databricks로 할것! 

# Iceberg
- Table format
- 테이블의 변경 사항과 버전을 어떻게 관리할 것인가?

# Apache Spark
- Distributed data processing engine
- 대규모 데이터를 여러 partition으로 나누어
  병렬 및 분산 처리할 수 있도록 지원함.
- 여러 computing resources를 활용하여
  single-machine의 한계를 극복할 수 있음.
- Local mode와 cluster mode 모두 지원.
- How does distributed computing work?
- Driver (plan & coordinate) and Executors
```
              Driver
       (Plan & Coordinate)
                 │
       ┌─────────┼─────────┐
       ▼         ▼         ▼
   Executor  Executor  Executor
    Task 1    Task 2    Task 3
    Task 4    Task 5    Task 6
```
- Driver: 전체 작업을 계획하고 task를 분배 및 관리하는 역할
- Executor: 실제 데이터를 가지고 연산하는 역할
- Partition: 데이터를 병렬 처리할 수 있도록 나눈 논리적인 단위
- Task: 일반적으로 하나의 partition을 처리하는 작업 단위

## Lazy Evaluation
- 바로 Spark가 각 transformation 결과를 즉시 전부 계산하는 것이 아니라, 어떤 연산을 수행할지 계획을 세움. 그리고 action들을 호출하면 실제로 필요한 연산이 실행됨.
- 번역하자면 지연 평가 정도? - 일단 해야 할 일을 기록해두고 실제 결과가 필요해지는 순간에 연산하는 방식
- Pandas - Eager Execution - 각 코드가 실행될 때 해당 연산 수행
- PySpark - Lazy Evaluation - Spark에서는 transformation을 작성하면 우선 실행 계획을 구성함. 파일 정보를 확인하는 등의 작업은 발생할 수 있지만, 각 transformation의 전체 결과를 즉시 계산하지는 않음.
예를들어서, PySpark로 밑에 코드를 쓰면:
```
df = spark.read.parquet("orders.parquet")

df = df.filter(df.price > 100)

df = df.select("customer_id", "price")

result = df.groupBy("customer_id").sum("price")
```
그러면 컴퓨터 안에서 이렇게 작동:
```
Filter           → 계획에 추가
Select columns   → 계획에 추가
Group by         → 계획에 추가
                        │
                        ▼
               Optimized Execution Plan
                        │
                   result.show()
                        │
                        ▼
                   실제 연산 실행
```
by doing this lazy evaluation, 전체 연산을 최적화할 수 있음!
- 근데 왜 굳이 미루냐? - 전체 실행 계획을 보고, 필요한 column들을 추려낸 후에, 필요하지 않은 column들은 아예 안읽고 더 최적의 방법을 생각해냄. 이 과정에서 column pruning, predicate pushdown, query optimization들이 등장하는 것.
- 한마디로 하자면: Lazy evaluation means Spark delays executing transformations until an action is triggered. This allows Spark to optimize the entire execution plan and avoid unnecessary computation.

## Shuffling
- 예를 들어서 groupby를 써서 무언가를 계산하고 싶다고 할 때, 같은 지역이 same executor에 모여 있는 게 아니라 다른 executor에 모여 있으면 같은 key의 데이터를 집계하기 위해서 partition 간의 데이터 or 부분 집계 결과를 재분배 해야함. 이거를 shuffling이라고 부름. This is very expensive operation, so as a data engineer/analytical engineer, reducing unnecesasry join, aggregation really important.

## Partitioning
| | Storage Partitioning | Spark Partitioning |
|---|---|---|
| 목적 | 불필요한 데이터 스캔 감소 | 효율적인 병렬 처리 |
| 대상 | 저장된 데이터 파일 | 처리 중인 데이터 |
| 예시 | `year=2026/month=12/` | `df.repartition(10)` |

## PySpark

- Python API for Apache Spark
- Python을 사용하여 Spark의 distributed processing 기능을 활용.

## Pandas vs PySpark

- Pandas: Small-to-medium datasets, single-machine processing
- PySpark: Large-scale datasets, distributed processing

## Trade-offs

- Spark는 scalability 측면에서 유리하지만,
  cluster initialization, task scheduling,
  data shuffling 등의 overhead가 발생할 수 있음.
- Small datasets에서는 Pandas가 더 효율적일 수 있음.

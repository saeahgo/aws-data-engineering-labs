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

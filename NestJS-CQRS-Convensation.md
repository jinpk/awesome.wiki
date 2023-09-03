# Anywebtoon Backend Design

## CQRS Model

### Structure 

`/{domain}`

- `/entities`: 데이터베이스 객체 모음
- `/commands`: 커맨드 클래스 모음
    * Command Class의 Field는 상태 변경혹은 생성을하기 위해 필요한 컬럼으로 구성
- `/queries`: 쿼리 클래스 모음
    * Query Class의 Field는 검색 필드 및 검색 조건 관련 컬럼으로 구성
- `/events`
    * Command의 성공 Event 모음
- `/handlers` - 커맨드 및 쿼리의 비지니스 로직 구현 핸들러 
    * 1개의 커맨드 및 쿼리는 1개의 핸들러 파일에 구현
- `/controllers`: 컨트롤러 클래스 모음
    * Swagger 명세 
    * DTO 및 요청 유효성 검증 
    * 권한 검증 
    * 로깅 
    * DTO와 Model간의 맵핑
- `/dtos`: Frontend <> Backend 간 Network Payload 모음
- `module.ts`

### Common

1. api의 요청과 응답 지점인 controller layer는 컨트롤러마다 고유한 DTO를 가지며 frontend에서 필요한 필드로만 구성한다.
    * Controller 함수명은 {action}{Target}
    * DTO는 {Action}{Target}Request | {Action}{Target}Response의 naming 규칙을 따른다. 
    * DTO는 controller layer내에서만 사용할 수 있으며 비지니스 로직으로 가기 위해서는 별도의 Model을 만들어서 controller에서 DTO <> Model간 맵핑한다. 
   
2. DTO는 Interface를 공통 모듈에 우선 구현하고, 도메인 고유 Dto folder에서 해당 Interface를 상속 받는 DTO Class를 만든다.
    * Query ViewModel도 동일

### Command 

1. 명확히 정의된 도메인 내에서 기능을 구현하기 위한 Entity를 설계 

2. 도메인의 Entity에 직접작인 생성 및 상태 변경 책임을 가진다.

3. 다른 도메인과 연결된 경우 Service Layer를 통하거나 async event 기반으로 구현하며 도메인간 결합을 없앤다.

4. 모든 상태 변경은 상태 변경 성공의 이벤트를 발생시킨다. 

5. 가능한 상태 변경은 어떠한 값도 응답하지 않는다. 

### Query

1. Query별 ViewModel Interface를 각각 설계하여 중요한 정보만 Client에 내려준다. 
    DTO는 ViewModel Interface를 상속받는 Class 혹은 자체 

2. 간단한 조회(단일 도메인 조회 등)는 Domain의 entity에서 직접 호출한다.

3. 복잡한 조회(여러 도메인의 결합 조회)는 아래 구현 가능한 순서로 처리한다. 
    1. 조회 로직에서 도메인 간의 결합이 없는 경우는 서버에서는 도메인별 간단한 조회를 구현하고 Frontend에서 각 도메인에 호출한다. (서버가 어그리게이트 역할을 하지 않음.)
    2. 조회 로직에서 도메인 간의 결합이 있는 경우(Join 등)는 Entity를 사용하지 않고 전체 데이터베이스 접속 Layer(connector)를 가져와 Join 후 ViewModel을 별도로 설계하여 Client에 내려준다. (ViewModel Interface 설계 > DTO에서 ViewModel을 응답 Type으로 구성)
    3. 도메인 간의 결합과 복잡도가 높은 경우는 ViewEntity를 설계하여 Command Event의 Listener를 통해 view data를 적재하고 조회시 그대로 내려준다.

### Error

1. error는 별도 Package에서 도메인별로 고유하게 관리하며 모든 비지니스 로직에서는 이 Error를 throw 한다. 
2. code는 1부터 시작하며(0은 성공) 한번 설계한 code는 절대 변경하지 않는다. 
3. status는 server에서 해당 error 발생시 인터셉터에서 http status code로 맵핑하는 용도로 사용된다.

```
CommonError {domain: string; code: number; message: string; status: number, data: any}
```
## 프로젝트 설계

[프로젝트 설계 과정](https://hwicode.tistory.com/entry/%EA%B3%84%ED%9A%8D%ED%91%9C-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EA%B3%84-%EA%B3%BC%EC%A0%95-1)

[프로젝트를 만들게 된 계기, 목적, 기능 설명 글](https://github.com/hwicode/schedule/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EB%AA%85)

[User Story](https://github.com/hwicode/schedule/issues/5)

[프로젝트의 프론트 뷰](https://github.com/hwicode/scheule-front)

<br><br>

## 패키지 의존성

<img src="https://github.com/hwicode/schedule/assets/95541996/f23a7b3c-374e-4457-af6a-c27b1d541ef3" width="600" height="300">

<br>

참고 : 점선은 인터페이스 구현

<br><br>

## 프로젝트 목표

- 나 자신에 대한 정보를 기록하기 위한 계획표를 작성하는 것이 목표입니다.
- DDD를 이용해서 코드들의 응집도를 높이고 결합도를 낮출 것입니다.
- 객체지향적인 코드를 작성하고 클린 코드를 작성할 것입니다.
- 코드를 작성하자마자 테스트를 작성할 것 입니다.
- 프로젝트를 진행하면서 했던 고민 사항들 이슈에 기록할 것입니다.(concern 태그가 붙어 있습니다.)

<br><br>

## 프로젝트 주요 고민

#### DDD
- 애그리게잇을 어떻게 구성해야 할까?
- [애그리게잇 양방향 의존성 제거](https://github.com/hwicode/schedule/issues/105)
- [하나의 DB 테이블에 여러 개의 엔티티 매핑](https://github.com/hwicode/schedule/issues/29)
- [하나의 바운디드 컨텍스트를 둘로 나눠야 하는 지에 대한 고민](https://github.com/hwicode/schedule/issues/65)
- [애플리케이션 레이어의 클래스들을 역할에 맞게 분리](https://github.com/hwicode/schedule/issues/70)

<br>

#### 객체지향
- [PrePostService를 통한 복잡도 해결 과정](https://github.com/hwicode/schedule/issues/133)
- [전략 패턴을 통해 외래키 제약 조건을 제거하는 로직 구현](https://github.com/hwicode/schedule/issues/101)
- [변경 가능성이 있는 서비스 레이어에 인터페이스 적용](https://github.com/hwicode/schedule/issues/36)
- [컨트롤러에서 요청 받은 DTO를 서비스에서도 사용해도 될까?](https://github.com/hwicode/schedule/issues/16)
- [TimeTable에 유효성 검증을 담당하는 객체 생성](https://github.com/hwicode/schedule/issues/51)

<br>

#### JPA

- [JPA를 사용하지 않고 JDBC를 통해 테이블을 직접 조회](https://github.com/hwicode/schedule/issues/120)
- [프록시 객체로 인해 발생한 문제](https://github.com/hwicode/schedule/issues/111)
- [테스트에서 @Transactional 없애게 된 이유](https://github.com/hwicode/schedule/issues/26)
- [osiv 설정 false로 변경](https://github.com/hwicode/schedule/issues/12)
- [default_batch_fetch_size를 추가 과정](https://github.com/hwicode/schedule/issues/14)
- [영속성 컨텍스트와 JPQL의 동작 착각](https://github.com/hwicode/schedule/issues/11)

<br>

#### 글로벌 예외 처리
- [ResponseEntityExceptionHandler 클래스 중 몇 가지 메서드만 오버라이드한 이유](https://github.com/hwicode/schedule/issues/22)
- [DB에서 에러가 발생했을 때, 사용자에게 알려줘야 하는 에러는 무엇일까?](https://github.com/hwicode/schedule/issues/88)

<br>

#### 성능
- [DB 인덱스 정리](https://github.com/hwicode/schedule/issues/128)
- [DB 페이징](https://github.com/hwicode/schedule/issues/123)
- [CalendarProviderSerice를 생성한 이유](https://github.com/hwicode/schedule/issues/80)
- [ReviewDate를 생성한 이유](https://github.com/hwicode/schedule/issues/107)
- [ReviewCycle에 제1정규화를 적용하지 않은 이유](https://github.com/hwicode/schedule/issues/91)

<br>

#### 기타
- [프로젝트의 컨트롤러들 url 수정](https://github.com/hwicode/schedule/issues/60)
- [MDC에 쿼리 카운터와 API 총 소요 시간 추가](https://github.com/hwicode/schedule/issues/89)
- [HTTP GET 메서드를 사용해서 리소스를 생성한 부분, 생성 기능과 조회 기능으로 나눔](https://github.com/hwicode/schedule/issues/129)
- [태그 검색어 자동 완성 기능](https://github.com/hwicode/schedule/issues/126)
- [도메인의 조회 시 유저(소유자) 검증 기능을 만들 때, 고려 사항](https://github.com/hwicode/schedule/issues/153)

<br><br>

### 중요도가 떨어지는 이슈

<details>
<summary>세부 내용</summary>

### 도메인
+ [Status를 TaskStatus와 SubTaskStatus로 나눈 이유, DTO에 있던 toEntity() 제거 이유](https://github.com/hwicode/schedule/issues/28)
+ [캘린더 -> Goal, Goal -> SubGoal 이름 변경 기능이 있는 이유](https://github.com/hwicode/schedule/issues/74)
+ [캘린더에 목표 추가 기능이 있는 이유](https://github.com/hwicode/schedule/issues/75)
+ [Goal에 CalendarGoal 삭제 기능이 있는 이유](https://github.com/hwicode/schedule/issues/76)
+ [복습 기능을 위해 ReviewTask를 만든 이유](https://github.com/hwicode/schedule/issues/93)
+ [timetable 패키지를 daily_schedule 패키지로 옮긴 이유](https://github.com/hwicode/schedule/issues/95)
+ [review 패키지에서 애그리게잇의 양방향 의존성 제거](https://github.com/hwicode/schedule/issues/99)
+ [Goal에서 CalendarGoal를 삭제하는 기능을 없앤 이유](https://github.com/hwicode/schedule/issues/106)
+ [메모에 태그를 추가할 때 갯수 제한을 둠](https://github.com/hwicode/schedule/issues/113)

<br><br>

### MySQL
+ [LearningTime에 있는 task 외래키 연관관계 제거 (전략 패턴을 통해 추후에 리팩토링함)](https://github.com/hwicode/schedule/issues/61)
+ [MySQL DATE -> TIMESTAMP 타입으로 변경한 이유](https://github.com/hwicode/schedule/issues/103)
+ [캘린더 조회 시 쿼리 발생 갯수](https://github.com/hwicode/schedule/issues/117)
+ [daily_schedule 테이블과 DailyChecklist 엔티티에 총 점수와 성취도 필드 추가](https://github.com/hwicode/schedule/issues/118)

<br><br>

### 기타
+ [@Valid, @Validated 테스트 작성](https://github.com/hwicode/schedule/issues/87)
+ [DTO에서 복습 주기를 받을 때, 중복된 값을 없애기 위해 Set 자료 구조를 사용함](https://github.com/hwicode/schedule/issues/109)

<br><br>

### 취소된 기능
+ [컨트롤러에서 잘못 사용된 애노테이션 수정](https://github.com/hwicode/schedule/issues/63)
+ [DataHelper에서 dto 생성 기능 삭제](https://github.com/hwicode/schedule/issues/64)
+ [외부에서 발생한 에러를 담당하는 NotValidExternalRequestException 생성](https://github.com/hwicode/schedule/issues/67)
+ [response dto에 애노테이션 삭제함](https://github.com/hwicode/schedule/issues/69)
+ [캘린더 패키지에서 잘못 사용된 url 및 http method 수정](https://github.com/hwicode/schedule/issues/85)
+ [NotValidExternalRequestException 삭제](https://github.com/hwicode/schedule/issues/102)
+ [모든 DTO들을 서비스 레이어로 옮김 (취소됨)](https://github.com/hwicode/schedule/issues/104)

</details>

<br><br>

## 테이블에 매핑된 엔티티

#### daily_schedule에 매핑된 엔티티들

<img src="https://github.com/hwicode/schedule/assets/95541996/a3746ca2-adab-4e0c-8c01-5e53e50d51be" width="600" height="300">

<br>

#### task에 매핑된 엔티티들

<img src="https://github.com/hwicode/schedule/assets/95541996/5e440670-87aa-493e-be3e-b5526eacdf7a" width="600" height="300">

<br>

#### sub_task에 매핑된 엔티티들

<img src="https://github.com/hwicode/schedule/assets/95541996/fe6c5b49-4942-4354-a701-b35a09856510" width="600" height="300">

<br>

## ERD

<img src="https://github.com/hwicode/schedule/assets/95541996/2e3141a2-f89c-4d17-98e0-1b9026557491" width="800" height="500">

<br>

## 서비스 화면

#### 캘린더 화면

<img src="https://github.com/hwicode/schedule/assets/95541996/5264c6ab-2839-4069-98f6-7edbc03912a7" width="600" height="500">

<br><br>

#### 계획표 화면

<img src="https://github.com/hwicode/schedule/assets/95541996/d058f80d-fb60-433f-a775-db6c8a4d0d96" width="600" height="500">

<br><br>

#### 로그인 화면

![프론트 로그인 화면](https://github.com/hwicode/schedule/assets/95541996/a09aeaa0-4648-4f40-9ecc-b385a3b61278)

<br><br>

#### 검색 화면

<img src="https://github.com/hwicode/schedule/assets/95541996/fa7fb390-8f24-445f-8606-bfb4de398323" width="600" height="500">

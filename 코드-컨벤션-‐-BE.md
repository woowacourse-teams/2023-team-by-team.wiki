---
# 🍃 백엔드 코드 컨벤션

## 1. 코드 스타일 컨벤션

- 기본적인, Style적인 코드 컨벤션은 아래 설정을 따른다.
    - 우아한테크코스 코딩 컨벤션 적용
    - Intellij 스타일 컨벤션 xml 적용
    
      [우아한테크코스 코딩 컨벤션](https://github.com/woowacourse/woowacourse-docs/tree/main/styleguide/java)
    
- 클래스 선언부와 필드 사이에 줄바꿈을 한다.
- 모든 파일 마지막에는 공백라인 1줄 추가한다.
- 패키지명은 단수로 작성한다.
- 파라미터의 코드 줄바꿈은 120자 (인텔리제이 가이드라인)이 넘어갈 때 하나씩 줄바꿈한다.
```java
 public Member(
            final Name name,
            final Email email,
            final ProfileImageUrl profileImageUrl,
            final List<MemberTeamPlace> memberTeamPlaces
    ) {
        ...
    }
```

<br>

## 2. Java 코딩 컨벤션
- 객체지향 생활 체조 원칙을 기본으로 한다. (커스텀)
    - 한 메소드에 오직 한 단계의 들여쓰기(indent)만 한다.
    - `else` & `switch`를 사용하지 않는다.
    - 모든 원시값과 문자열을 포장한다. 단, 식별자 (Long id)는 예외로 한다.
    - 한 줄에 점을 하나만 찍는다.
    - 줄여쓰지 않는다(축약 금지).
    - 모든 엔티티는 작게 유지한다. - (단일 책임 원칙을 지키도록 노력한다.)
    - 일급 컬렉션을 쓴다.
    - 단순 값을 꺼내는 Getter 대신 객체에 메시지를 던지자.

- 객체 생성 시 기본은 생성자를 사용하고, 필요한 경우만 정적 팩토리 메소드를 사용한다.
    - 정적 팩토리 메소드 네이밍 컨벤션
      - 기본적으로는 of(파라미터 2개 이상), from(파라미터 1개)를 사용한다.
      - 추가적으로 비즈니스 로직이 추가되는 경우에 취향에 맞게 네이밍 후 코드리뷰를 거친다.
    - 정적 팩토리 메소드를 사용하는 경우
        - 캐싱
        - 생성자에 네이밍을 하고 싶을 때 사용
        - 주요 비지니스 로직이 있으면 생성 메서드 사용
    - 정적 팩토리 메소드 사용 시 생성자는 `private`으로 막아둔다.

- **`Lombok` 사용 (경험 후 추후 수정 가능 - 초기 코드리뷰 시 주의해서 보기)**
    - 빌더는 팀원과 논의하여 필요할 때 사용하는것을 원칙으로 한다.

- `record`는 `Dto`에서만 사용한다.
- 코드 작성은 `트랜잭션 스크립트 패턴`이 아닌 `도메인 모델 패턴`으로 한다.
    - `트랜잭션 스크립트 패턴` : 비즈니스 로직을 `Service` 계층에서 처리
    - `도메인 모델 패턴` : 비즈니스 로직을 도메인 계층에서 처리
- 타입추론(`var`)은 사용하지 않는다.
- `final` 키워드 사용 범위
    - 필드
        - 단 Entity Field는 final을 붙이지 않는다.
    - 메소드 파라미터
    - 지역 변수

- 컬렉션 변수명은 `Map`을 제외한 컬렉션을 복수형으로 한다.
- `Vo`에서 인스턴스 변수 네이밍은 `value`로 한다.
- `Dto`, `Entity`, `Vo`는 클래스명으로 사용하지 않는다.
- 서비스에서 `Request`를 받고, `Response`를 반환한다.
- `Request`와 `VO`에서 검증은 중복으로 한다.
- 응답 메시지 끝에 마침표를 추가한다.
```java
"다시 입력해주세요" // bad
"다시 입력해주세요." // good
```

<br>

## 3. 스프링 코딩 컨벤션
- **`@Transactional`**
    - 클래스 레벨에는 기본 `@Transactional` 사용한다.
    - 조회 메소드에서 메소드 레벨에 `@Transactional(readOnly = true)` 사용한다.
    - **(readOnly = true 붙였는지 초기 코드리뷰 시 주의해서 보기)**
    
    ```java
    @Transactional
    public class MemberService {
    
    	
    		@Transactional(readOnly = true)
    		public Response findMembers(...) {			
    				...
    		}
    
    		public void addMember(...) {
    				...
    		}
    }
    ```
    
- `ResponseEntity`를 사용한다.

<br>

## 4. 테스트

- 테스트 메서드명은 영어로 하고, `@DisplayName` 에 한글을 사용한다.
    - 네이밍 컨벤션
        - 카멜 케이스로 한다.
        - `Test`는 붙이지 않는다.
        - 정상 케이스 메소드 명은 `successXxx`, 예외 케이스 메소드 명은 `failXxx` 로 한다.
    - DisplayName 컨벤션
        - 생성 로직에 대한 테스트 메서드 명은 `~ 생성한다.`로 통일한다.
        - 예외 케이스에 대한 테스트 메서드 네이밍은 `~ 하면 예외가 발생한다.`로 통일한다.
- 테스트 클래스의 빈 주입은 필드 주입을 사용한다.
- 테스트에서는 `given, when, then 패턴`을 사용한다.
    - given, when, then을 나누기 곤란한 경우 given, when & then 처럼 `&` 으로 합쳐 작성한다.
- 예외 테스트는 예외 메시지도 검증한다.
- 생성 테스트는 필드도 검증한다.

<br>

## 5. DB 컨벤션
- 테이블은 스네이크 표기법을 따른다.
- 테이블 이름이 예약어인 경우 최대한 동의어를 사용해보고 마지막에 강제로 입력하는 방법을 사용한다.

<br>

## 추후 논의

- 패키지 구조
    - 도메인 패키지 구조를 사용한다.
- 로깅 (로그 레벨)
- Mockist, Classist
    - **협력 객체를 Mocking 할지? 실제 객체를 사용할지? (추후 정하기)**
- 테스트 범위
    - 단위 테스트
    - Slice Test (Controller, Service)
    - 통합 테스트 (Service - Repository)
    
- DB 개발 환경에서 FK 삭제할지?
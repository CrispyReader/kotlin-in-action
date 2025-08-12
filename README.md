<details>
<summary>memo</summary>

### 71p 코틀린 컴파일 과정

- kotlinc <소스파일/디렉토리> -include-runtime -d <jar 이름>
  - kotlin api / 확장 함수 등을 지원하기 위해 runtime 포함이 필요함.
- 빌드 시스템은 자동으로 조합
  - gradle / maven 차이

### 76p 코틀린스럽다

- 뭔가 typescript + python + ruby 조합 같다.

### 107p - 109p Expr

- 식이라는 의미의 interface로 정의한 것
- 스마트 케스트: 변경할 수 없는(val) 변수에 대해서 타입 추론 해줌
  - 121p는 비교 구문 이상함.
- 식 / 문
  - when(switch), if, in, !in, is, !is 등은 식
  - for, while, do while은 문
- 범위는 .. 로 할 수 있고, down/until to x step y 로 내려가는거 해볼 수 있음

### 137p

- 함수 선언 시에 기본값 선언 가능
- recompile 안되면 로딩이 안되는 관계로,  dev tools에서는 어떻게 되는 걸까?

### 139p-141p

- 코틀린 최상위 함수 -> static 함수을 가진 패키지 클래스로 변환됨
- 코틀린 최상위 변수 -> 위와 동일 + const 쓰면 final

### 149p

- 함수 확장 사용시에 상위 함수에 정의된 함수가 호출됨
- type guard 쓰더라도 동일할 거라고 예상됨 -> view에서 확장했기 때문에 View의 함수가 호출 되지 않을까? 나중에 한번 해봐야겠다.

### 153p

- java + 확장 함수 => kotlin 확장 API

### 158p

- kotlin split은 regex 받음
- string/char로 넣어도 해줌

### 160p

- parse path 함수 구현 부가 있음

### 169p

- 확장 함수 엄청 유용하다
- 중복이 걱정되긴 한다.
- TS prototype과 비슷하게 하는 느낌이긴 하다.

### 173p

- Unit = java void

### 175p

- 두 인터페이스에 동일한 메소드 있으면 하위에서 두개 호환되게(선택) 구현하도록 한다.

### 177p

- 코틀린의 모든 클래스와 메서드는 기본 final, override 한 경우 기본 open

### 189p

- sealed => 상속시 하위 관리 가능 -> 케이스 처리에 좋음

### 195p

- 생성자() => 초기화시 super() 대신 생성자 쓰는거

### 201p

- 초기화시 함수 대신 property 사용 (interface)
    1. 예외 없을 때
    2. 계산 비용이 낮을 때
    3. 객체 상태가 동일할때 동일 결과가 나와야 할때


</details>
# ☕ 실전 자바 중급편 (핵심 API · 예외 · 제네릭 · 컬렉션 · 스트림)

> 인프런 로드맵의 **「실전 자바 - 중급 1편 & 2편」** 핵심 내용을 모두 담아, 초보자도 바로 따라 치며 실행할 수 있는 **순수 Java 실습 코드**와 **실무·내부 원리 심화(Deep Dive)**로 완성한 강의 노트입니다.

---

## 🎯 이 강의를 끝내면 달라지는 점

1. `String` 비교, `equals()`/`hashCode()`, 불변 객체, `Enum`, `LocalDateTime`, 예외 처리 등 **실무 자바 코드의 80%를 차지하는 핵심 도구**를 자유자재로 다룹니다.
2. 배열의 한계를 넘어 **`ArrayList`, `HashSet`, `HashMap`, `ArrayDeque`와 제네릭(`<T>`)의 내부 원리(해시·빅오)**까지 완벽하게 이해합니다.
3. 람다·스트림·`Optional`까지 익혀 **현대적인 자바/스프링 백엔드 코드**를 깔끔하게 작성할 수 있습니다!

---

## 🗺️ 전체 커리큘럼 & 학습 로드맵

```mermaid
flowchart TD
    M1["1강. Object와 동등성<br/>(toString · equals)"] --> M2["2강. 불변 객체와 String<br/>(String Pool · StringBuilder)"]
    M2 --> M3["3강. Wrapper와 Enum<br/>(오토박싱 · 객체지향 Enum)"]
    M3 --> M4["4강. 날짜·시간 & 중첩/익명 클래스<br/>(LocalDateTime · 람다 연결)"]
    M4 --> M5["5강. 예외 처리 완전 정복<br/>(Checked vs Unchecked)"]
    M5 --> M6["6강. 제네릭 (Generic)<br/>(<T> · extends · 와일드카드)"]
    M6 --> M7["7강. 컬렉션과 List<br/>(ArrayList vs LinkedList)"]
    M7 --> M8["8강. 해시(Hash)와 Set<br/>(해시 충돌 · hashCode)"]
    M8 --> M9["9강. Map과 Stack/Queue/Deque<br/>(HashMap · ArrayDeque)"]
    M9 --> M10["10강. 정렬과 불변 컬렉션<br/>(Comparable · Comparator)"]
    M10 --> M11["11강. 람다 · 스트림 · Optional<br/>(모던 자바 실전 핵심)"]
    M11 --> M12["부록. 종합 실습 & 중급 면접 Q&A 15선"]
```

| 챕터 | 제목 | 핵심 입문 키워드 | 🔥 심화 (Deep Dive) 키워드 |
| :--- | :--- | :--- | :--- |
| **1강** | [Object와 동등성](./01-object-and-equals.md) | 최상위 `Object`, `toString()`, `==` vs `equals()` | `equals()`와 `hashCode()` 계약, IDE/Lombok 생성 |
| **2강** | [불변 객체와 String](./02-immutable-and-string.md) | 공유 참조 버그, 불변 설계, `StringBuilder` | String Pool(문자열 풀), `String`이 불변인 이유 |
| **3강** | [Wrapper와 Enum](./03-wrapper-and-enum.md) | `Integer`, 오토박싱, 타입 안전 `Enum` | `Integer` 캐시(`-128~127`), `Enum`으로 `if/else` 제거 |
| **4강** | [날짜·시간과 중첩/익명 클래스](./04-time-and-nested.md) | `LocalDateTime`, `Duration`, 정적 중첩/익명 클래스 | 타임존(`Instant`/`ZonedDateTime`), 익명 클래스 → 람다 |
| **5강** | [예외 처리 완전 정복](./05-exception-handling.md) | Checked vs Unchecked, `try-with-resources` | 실무에서 `RuntimeException`을 기본으로 쓰는 이유 |
| **6강** | [제네릭 (Generic)](./06-generics.md) | `<T>` 타입 안전성, `<T extends ...>`, 와일드카드 `?` | 타입 이레이저(Type Erasure), PECS 원칙 |
| **7강** | [컬렉션과 List](./07-collection-list.md) | `ArrayList` vs `LinkedList`, 시간 복잡도 | 실무에서 `ArrayList`가 거의 항상 빠른 이유 (CPU 캐시) |
| **8강** | [해시(Hash)와 Set](./08-hash-and-set.md) | 해시 인덱스, 충돌 체이닝, `HashSet`/`TreeSet` | `hashCode()` 누락 시 `HashSet` 중복 사고 원리 |
| **9강** | [Map과 Stack/Queue/Deque](./09-map-and-deque.md) | `HashMap`, `getOrDefault`, `ArrayDeque` | `Stack` 클래스 비권장 이유, `HashMap` 레드-블랙 트리 |
| **10강** | [정렬과 불변 컬렉션](./10-sorting-and-utils.md) | `Comparable`, `Comparator`, `List.of()` | `Comparator.comparing().thenComparing()` 체이닝 |
| **11강** | [람다 · 스트림 · Optional](./11-lambda-stream-optional.md) | `filter`/`map`/`toList()`, `Optional` 안전 처리 | `orElse` vs `orElseGet` 함정, 스트림 지연 연산 |
| **부록** | [종합 실습 & 면접 Q&A](./12-practice-and-interview.md) | `Enum` + `HashMap` + `Stream` 미니 주문 관리 | 자바 중급 실무 기술 면접 Q&A 15선 |

---

## 🛠️ 실습 환경 (기존 프로젝트 그대로 사용 가능!)
- 기존 **`java-oop-study`** 프로젝트 아래에 **`mid01` ~ `mid11`** 패키지를 이어서 만들거나, 새 순수 Java 21 프로젝트(`java-mid-study`)를 만들어 진행하세요!
- 모든 챕터의 코드는 외부 라이브러리 없이 **순수 Java `main()`으로 바로 실행**됩니다.

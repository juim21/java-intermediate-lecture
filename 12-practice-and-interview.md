# 부록. 자바 중급 종합 실습 & 면접 Q&A 15선

> **축하합니다! 🎉** `Object`, 불변/`String`, `Enum`, 날짜·시간, 예외 처리, 제네릭, 컬렉션(`List`/`Set`/`Map`/`Deque`), 정렬, 람다·스트림·`Optional`까지 **현대 자바 백엔드 개발자의 필수 무기를 모두 완주**하셨습니다!

---

## 1. 🛠️ 종합 따라하기 실습: BeanCafe 주문 관리기 (`Enum` + `HashMap` + `Stream` + 커스텀 예외)

중급편에서 배운 핵심 기술들을 **단 하나의 파일**에 녹여 직접 실행해 보세요!

```java
package mid12;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

public class CafeOrderManagerMain {

    enum Category { COFFEE, ADE, DESSERT }

    record Menu(String name, int price, Category category) {}

    static class MenuNotFoundException extends RuntimeException {
        public MenuNotFoundException(String name) {
            super("존재하지 않는 메뉴입니다: " + name);
        }
    }

    public static void main(String[] args) {
        // 1. 메뉴판 등록 (HashMap으로 O(1) 조회!)
        Map<String, Menu> menuBoard = Map.of(
                "아메리카노", new Menu("아메리카노", 4500, Category.COFFEE),
                "카페라떼", new Menu("카페라떼", 5000, Category.COFFEE),
                "레몬에이드", new Menu("레몬에이드", 5500, Category.ADE),
                "치즈케이크", new Menu("치즈케이크", 6500, Category.DESSERT)
        );

        // 2. 고객 주문 대기열 (ArrayDeque Queue!)
        Deque<String> orderQueue = new ArrayDeque<>(List.of("아메리카노", "치즈케이크", "아메리카노", "없는메뉴"));
        List<Menu> completed = new ArrayList<>();

        while (!orderQueue.isEmpty()) {
            String menuName = orderQueue.poll();
            try {
                Menu menu = Optional.ofNullable(menuBoard.get(menuName))
                        .orElseThrow(() -> new MenuNotFoundException(menuName));
                completed.add(menu);
            } catch (MenuNotFoundException e) {
                System.out.println("⚠️ 주문 스킵: " + e.getMessage());
            }
        }

        // 3. Stream으로 총 매출 & 커피 카테고리 주문 수 집계
        int totalSales = completed.stream().mapToInt(Menu::price).sum();
        long coffeeCount = completed.stream().filter(m -> m.category() == Category.COFFEE).count();
        String now = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm"));

        System.out.println("=== [" + now + "] 정산 결과 ===");
        System.out.println("완료 건수: " + completed.size() + "건 (커피 " + coffeeCount + "잔)");
        System.out.println("총 매출액: " + totalSales + "원");
    }
}
```

---

## 2. 자바 중급 기술 면접 핵심 Q&A 15선

### Q1. `==` 연산자와 `equals()` 메서드의 차이는?
> **모범 답안**: `==`는 두 변수가 같은 메모리 주소를 가리키는지 보는 **동일성** 비교이고, `equals()`는 객체의 내부 값(논리적 내용)이 같은지 보는 **동등성** 비교입니다. 단, 기본 `Object.equals()`는 `==`와 같으므로 반드시 오버라이딩해야 합니다.

### Q2. `equals()`를 오버라이딩할 때 `hashCode()`도 반드시 함께 오버라이딩해야 하는 이유는?
> **모범 답안**: `equals()`가 `true`인 두 객체는 반드시 같은 `hashCode()`를 반환해야 한다는 자바 규약 때문입니다. 이를 지키지 않으면 `HashSet`, `HashMap` 등 해시 기반 컬렉션에서 같은 논리적 객체가 서로 다른 버킷에 배정되어 중복 제거와 키 조회가 실패합니다.

### Q3. `String`이 불변(Immutable)으로 설계된 이유는 무엇인가요?
> **모범 답안**: ① **String Pool(문자열 풀)**에서 리터럴을 안전하게 공유해 메모리를 절약할 수 있고, ② DB URL·경로 등이 중간에 변조되지 않아 보안에 유리하며, ③ `hashCode()`가 변하지 않아 `HashMap` 키로 안전하고 캐싱 성능이 뛰어나며, ④ 멀티스레드 환경에서 동기화 없이 스레드 안전하기 때문입니다.

### Q4. `String`, `StringBuilder`, `StringBuffer`의 차이는?
> **모범 답안**: `String`은 불변이라 반복 결합 시 임시 객체가 대량 생성됩니다. `StringBuilder`와 `StringBuffer`는 가변이며, `StringBuffer`는 `synchronized`가 적용되어 스레드 안전하지만 느리고, `StringBuilder`는 동기화가 없어 단일 스레드(지역 변수)에서 가장 빠릅니다.

### Q5. `Integer a = 100; Integer b = 100;`은 `a == b`가 `true`인데 `200`은 왜 `false`인가요?
> **모범 답안**: `Integer.valueOf()`가 성능 최적화를 위해 `-128 ~ 127` 범위의 객체를 내부 캐시(`IntegerCache`)에 미리 생성해 재사용하기 때문입니다. 범위 밖 숫자는 새 객체가 생성되므로 래퍼 클래스 비교는 항상 `equals()`를 사용해야 합니다.

### Q6. `Enum`을 사용하면 단순 `static final` 상수 대비 어떤 장점이 있나요?
> **모범 답안**: 컴파일 시점에 허용된 값만 들어오도록 **타입 안전성**을 보장하며, 필드와 메서드를 직접 품어 조건문(`if/else`)을 객체 지향적으로 제거할 수 있습니다. 또한 JVM 내 싱글톤이므로 `==` 비교가 안전합니다.

### Q7. 체크 예외(`Exception`)와 언체크 예외(`RuntimeException`)의 차이와 실무 선택 기준은?
> **모범 답안**: 체크 예외는 컴파일러가 `try-catch`나 `throws`를 강제하고, 언체크 예외는 강제하지 않습니다. 실무에서는 복구 불가능한 예외 때문에 모든 계층에 `throws`가 오염되는 것을 막고 스프링 `@Transactional`의 자동 롤백을 받기 위해 **언체크 예외(`RuntimeException`)를 기본으로 사용**합니다.

### Q8. 자바 제네릭의 '타입 이레이저(Type Erasure)'란 무엇인가요?
> **모범 답안**: 컴파일 시점에만 제네릭 타입 안전성을 검사하고, 컴파일된 바이트코드에서는 타입 매개변수(`<T>`)를 제거해 `Object`(또는 상한 경계 타입)로 치환하는 방식입니다. 이로 인해 런타임에 `new T()`나 `instanceof T`를 사용할 수 없습니다.

### Q9. `ArrayList`와 `LinkedList`의 차이와 실무에서 `ArrayList`를 주로 쓰는 이유는?
> **모범 답안**: `ArrayList`는 연속 배열 기반으로 인덱스 조회가 $O(1)$, 앞쪽 삽입/삭제가 $O(n)$이고, `LinkedList`는 노드 연결 기반으로 앞쪽 삽입/삭제가 $O(1)$, 인덱스 조회가 $O(n)$입니다. 실무에서는 연속 메모리 배치 덕분에 **CPU 캐시 적중률(지역성)**이 압도적으로 높은 `ArrayList`를 거의 항상 선택합니다.

### Q10. `HashMap`의 동작 원리와 Java 8에서의 성능 개선점은?
> **모범 답안**: Key의 `hashCode()`를 배열 크기로 나눈 버킷 인덱스에 저장해 평균 $O(1)$로 조회합니다. 충돌 시 같은 버킷에 연결 리스트로 체이닝하며, Java 8부터는 한 버킷에 노드가 **8개 이상** 쌓이면 **레드-블랙 트리(Red-Black Tree)**로 전환해 최악의 경우에도 $O(\log n)$을 보장합니다.

### Q11. 자바에서 `Stack` 클래스 대신 `ArrayDeque`를 권장하는 이유는?
> **모범 답안**: `java.util.Stack`은 구식 클래스인 `Vector`를 상속받아 모든 메서드에 `synchronized` 락이 걸려 단일 스레드에서 불필요하게 느리고, 잘못된 인덱스 접근(`get(i)`)도 허용하는 설계 결함이 있기 때문입니다. `ArrayDeque`는 동기화 오버헤드 없이 배열 기반으로 훨씬 빠릅니다.

### Q12. `Comparable`과 `Comparator`의 차이는?
> **모범 답안**: `Comparable`은 클래스 내부에 구현하는 **기본(자연) 정렬 기준 1개**(`compareTo`), `Comparator`는 클래스 외부에서 상황별로 교체해 주입하는 **커스텀 정렬 기준**(`compare`)입니다.

### Q13. `Arrays.asList()`와 `List.of()`의 차이는?
> **모범 답안**: `Arrays.asList()`는 크기 변경(`add`/`remove`)만 불가하고 `set()`으로 값 수정과 `null` 요소가 허용되지만, `List.of()`는 수정·추가·삭제·`null` 모두 금지하는 **완전 불변 리스트**입니다.

### Q14. `Optional`의 `orElse()`와 `orElseGet()`의 차이는?
> **모범 답안**: `orElse()`는 `Optional`에 값이 이미 존재해도 인자로 넘긴 표현식/메서드가 **무조건 실행**되지만, `orElseGet()`은 `Supplier` 람다를 받아 값이 **비어있을 때만 지연 실행**합니다. 따라서 메서드 호출이나 객체 생성 시 반드시 `orElseGet()`을 써야 합니다.

### Q15. 스트림(Stream)의 '지연 연산(Lazy Evaluation)'이란?
> **모범 답안**: `filter`, `map` 같은 중간 연산은 호출 즉시 전체 데이터를 순회하지 않고 연산 파이프라인만 기록해 두었다가, `toList`, `findFirst` 같은 최종 연산이 호출되는 시점에 필요한 요소만 최소한으로 계산(Short-circuit)하는 최적화 방식입니다.

---

## 🎓 다음 학습으로 바로 넘어가기!
이제 자바 기본(OOP) + 자바 중급(컬렉션·예외·제네릭·스트림)을 모두 탄탄하게 다지셨습니다!
- 🌱 **[스프링 기본편 (핵심 원리)](https://juim21.github.io/spring-core-lecture/)**
- 🚀 **[스프링 실전 중급편 (MVC · JPA · 트랜잭션)](https://juim21.github.io/spring-intermediate-lecture/)**

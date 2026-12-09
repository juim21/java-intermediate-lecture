# 11강. 람다(Lambda) · 스트림(Stream) · `Optional` 실전 핵심

> **한 줄 요약**: 현대 자바/스프링 코드를 읽을 때 절대 빼놓을 수 없는 3대장 — **람다(`->`)**, 컬렉션을 파이프라인처럼 가공하는 **스트림(`filter`/`map`/`toList`)**, `null` 지옥을 끝내는 **`Optional`**을 한 방에 정리합니다!

---

## 1. 람다(Lambda) & 스트림(Stream) 파이프라인

### 🏭 일상 비유: 공장 컨베이어 벨트
원래 `for`문 + `if`문 + 임시 `ArrayList` 10줄을 쓰던 코드를, **컨베이어 벨트(Stream)**에 올려 **"걸러내고(`filter`) → 변환하고(`map`) → 포장(`toList`)!"** 3단계로 선언형 코드로 줄입니다!

```mermaid
flowchart LR
    IN["메뉴 리스트<br/>[아메리카노 4500, 라떼 5000, 주스 6000]"] --> F["filter()<br/>5,000원 이상만 통과!"]
    F --> M["map()<br/>메뉴 이름(String)만 추출!"]
    M --> T["toList()<br/>최종 리스트 완성!"]
```

### 실무에서 90% 쓰는 스트림 메서드 5개
- **중간 연산 (파이프라인 연결)**: `filter(조건)`, `map(변환)`, `sorted(정렬)`, `distinct(중복제거)`
- **최종 연산 (결과 꺼내기)**: `toList()` (Java 16+), `count()`, `sum()` (`mapToInt`), `findFirst()` (`Optional` 반환), `anyMatch(조건)`

---

## 2. `Optional<T>` — "`null`일 수도 있는 상자!"

메서드가 값을 못 찾았을 때 그냥 `null`을 돌려주면, 호출한 쪽에서 까먹고 `.`을 찍다 **NPE**가 터집니다.
**`Optional<Menu>`**로 감싸 돌려주면 *"이 상자는 비어있을 수도 있으니 안전하게 꺼내 써!"*라고 컴파일러가 챙겨줍니다!

- `opt.orElseThrow(() -> new IllegalArgumentException("없음"))` — ⭐ **실무 1순위!** (JPA `findById()`의 단짝!)
- `opt.orElseGet(() -> createDefault())` — 비어있을 때만 기본값 생성!
- `opt.ifPresent(m -> ...)` — 값이 있을 때만 실행!
- ❌ **`opt.get()` 직접 호출 금지**: 비어있으면 `NoSuchElementException` 폭발!

---

## 🧪 직접 따라 치는 실습: Stream 파이프라인 & `Optional` 안전 조회

> 📁 파일 위치: `mid11/StreamOptionalMain.java`

```java
package mid11;

import java.util.*;

public class StreamOptionalMain {

    record Menu(String name, int price, boolean soldOut) {}

    public static void main(String[] args) {
        List<Menu> menus = List.of(
                new Menu("아메리카노", 4500, false),
                new Menu("카페라떼", 5000, false),
                new Menu("딸기스무디", 6500, true),
                new Menu("바닐라라떼", 5500, false)
        );

        // 1. 품절 아닌 메뉴 중 5,000원 이상인 메뉴의 이름만 가격 높은 순으로 뽑기!
        List<String> availableNames = menus.stream()
                .filter(m -> !m.soldOut())
                .filter(m -> m.price() >= 5000)
                .sorted(Comparator.comparingInt(Menu::price).reversed())
                .map(Menu::name)
                .toList();

        System.out.println("추천 메뉴 = " + availableNames);

        // 2. 품절 아닌 메뉴들의 총 가격 합계
        int total = menus.stream()
                .filter(m -> !m.soldOut())
                .mapToInt(Menu::price)
                .sum();
        System.out.println("판매 가능 메뉴 합계 = " + total + "원");

        // 3. Optional로 안전하게 메뉴 찾기
        Optional<Menu> found = menus.stream()
                .filter(m -> m.name().equals("에스프레소"))
                .findFirst();

        Menu result = found.orElseGet(() -> new Menu("기본 아메리카노", 4500, false));
        System.out.println("조회 결과 = " + result);
    }
}
```
```text
추천 메뉴 = [바닐라라떼, 카페라떼]
판매 가능 메뉴 합계 = 15000원
조회 결과 = Menu[name=기본 아메리카노, price=4500, soldOut=false]
```

---

## 🔥 3. 심화 (Deep Dive): 실무 단골 함정 — `orElse()` vs `orElseGet()` & 스트림 지연 연산

### 3-1. 면접 초단골: `orElse(createDefault())` vs `orElseGet(() -> createDefault())`
- **`orElse(createDefault())`**: `Optional` 안에 **값이 이미 들어있어도 `createDefault()` 메서드가 무조건 실행**됩니다!! (만약 그 안에 DB `INSERT`나 외부 API 호출이 있으면 대형 사고 💥!)
- **`orElseGet(() -> createDefault())`**: `Optional`이 **진짜 비어있을 때만(지연 실행)** 람다를 실행합니다!
- **규칙**: 이미 만들어진 단순 상수(`orElse("손님")`)만 `orElse`, 메서드를 호출하거나 객체를 생성할 때는 **무조건 `orElseGet()`**!

### 3-2. 스트림의 특징 2가지: 일회용 & 지연 연산(Lazy Evaluation)
1. **일회용**: 한 번 최종 연산(`toList()`)이 끝난 `Stream`은 재사용할 수 없습니다!
2. **지연 연산**: `filter()`, `map()`은 호출 시점에 즉시 실행되지 않고 설계만 쌓아뒀다가, 최종 연산(`findFirst()`, `toList()`)이 불리는 순간 필요한 만큼만 효율적으로 실행합니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 스트림은 **`filter`(거르기) → `map`(변환) → `toList()`(수집)** 3박자로 컬렉션 가공 코드를 선언적으로 만든다.
2. `Optional`은 `get()` 대신 **`orElseThrow()`**나 **`orElseGet()`**으로 안전하게 꺼낸다.
3. 메서드 호출·객체 생성 기본값에는 반드시 `orElse`가 아닌 **`orElseGet`**을 쓴다!

### 퀴즈
1. **Q1**: `Optional.of("아메리카노").orElse(heavyDbQuery())`를 실행하면, 값이 이미 있는데도 `heavyDbQuery()`가 실행될까?
2. **Q2**: `Optional`을 클래스의 필드(예: `private Optional<String> nickname;`)나 메서드 파라미터로 쓰는 것이 권장될까?

<details>
<summary>정답 및 해설 보기</summary>

1. **네, 실행됩니다!** 자바 문법상 메서드 인자가 먼저 평가되기 때문입니다. 이를 막으려면 `orElseGet(() -> heavyDbQuery())`를 써야 합니다!
2. **비권장(안티패턴)**입니다! `Optional`은 오직 **"반환값이 없을 수도 있는 메서드의 리턴 타입"**으로만 사용하도록 설계되었습니다. (필드로 쓰면 직렬화 불가·메모리 낭비!)

</details>

---
👉 마지막 부록: [부록. 자바 중급 종합 실습 & 면접 Q&A 15선](./12-practice-and-interview.md)

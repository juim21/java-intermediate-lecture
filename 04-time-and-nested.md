# 4강. 날짜·시간(`java.time`)과 중첩·익명 클래스

> **한 줄 요약**: 실무에서 매일 쓰는 **`LocalDate` / `LocalDateTime`**(불변 객체!) 사용법과, 클래스 안에 클래스를 두는 **정적 중첩 클래스 · 익명 클래스**(그리고 11강 **람다**로 이어지는 다리!)를 깔끔하게 정리합니다.

---

## 1. 자바 날짜와 시간: `java.time` 핵심 3대장

옛날 `Date`, `Calendar`는 가변 객체에 월(Month)이 0부터 시작하는 악명 높은 버그 투성이여서 **절대 쓰지 않습니다!**
Java 8+부터는 불변이고 직관적인 **`java.time`** 패키지를 씁니다:

| 클래스 | 담는 정보 | 실무 용도 |
| :--- | :--- | :--- |
| **`LocalDate`** | 날짜 (`2026-12-09`) | 생년월일, 예약일, 이벤트 시작/종료일 |
| **`LocalTime`** | 시간 (`14:30:00`) | 카페 영업 시작/마감 시간 |
| **`LocalDateTime`** | 날짜 + 시간 (`2026-12-09T14:30:00`) | **⭐ 실무 1순위**: 주문 일시, 가입 일시(`createdAt`) |
| **`Period` / `Duration`** | 날짜 간격 / 시간 간격 | D-Day 계산 / API 소요 시간 측정 |

> ⚠️ `LocalDateTime`도 **불변 객체**입니다! `dt.plusDays(7);`만 호출하면 원래 `dt`는 안 바뀌고, 반드시 `LocalDateTime nextWeek = dt.plusDays(7);`처럼 **반환값을 받아야** 합니다!

---

## 2. 중첩 클래스 & 익명 클래스 (언제 쓸까?)

클래스 안에 또 다른 클래스를 넣는 이유는 딱 하나: **"이 클래스는 오직 바깥 클래스 안에서만 쓰니까 가까이에 묶어 캡슐화하자!"**
*(예: `OrderResponse` 안에서만 쓰는 `Item`을 별도 파일로 빼지 않고 안쪽에 묶어두기!)*

### 2-1. 정적 중첩 클래스 (`static class`) vs 내부 클래스 (`static` 없는 `class`)
**🏠 비유: 독립된 별채 vs 본채에 전선으로 묶인 방**

| 구분 | 정적 중첩 클래스 (`static class`) ⭐ | 내부 클래스 (non-static `class`) |
| :--- | :--- | :--- |
| **관계** | 위치만 바깥 클래스 안일 뿐 **완전히 독립된 남남** | 바깥 객체(`Outer`)에 **보이지 않는 밧줄(`Outer.this`)로 묶임** |
| **생성 방법** | `new Outer.StaticNested()` *(바깥 객체 없이 혼자 생성 OK!)* | `outer.new Inner()` *(바깥 객체가 무조건 있어야 생성 가능!)* |
| **바깥 필드 접근** | 바깥의 `static` 변수만 접근 가능 | 바깥의 일반 인스턴스 변수(`private` 포함)도 바로 접근 가능 |
| **메모리 안전** | ✅ **안전** (바깥 객체 참조 안 가짐) | ⚠️ **메모리 누수 위험** (바깥 객체를 계속 붙잡고 있음!) |

> 💡 **실무 철칙**: 특별한 이유가 없으면 중첩 클래스에는 **무조건 `static`을 붙이세요!** *(클래스 안에 중첩 `record`나 `enum`을 넣으면 자바가 자동으로 `static`을 붙여줍니다.)*

### 2-2. 익명 클래스 (`new Interface() { ... }`) — "1회용 즉석 구현체"
인터페이스를 구현해야 하는데 **프로그램 전체에서 딱 1번만 쓰고 다시는 안 쓸 기능**이라면, 새 클래스 파일을 만들지 않고 **이름 없이 선언과 동시에 즉석에서 객체 1개를 생성**합니다!
```java
// ① 익명 클래스: 이름 없이 그 자리에서 바로 구현해서 1번 쓰고 버림!
Greeter anon = new Greeter() {
    @Override public void greet() { System.out.println("안녕하세요!"); }
};

// ② Java 8+ 람다: 메서드가 1개뿐인 익명 클래스를 1줄로 압축! (11강에서 상세 학습!)
Greeter lambda = () -> System.out.println("안녕하세요!");
```

### 💡 실무에서 실제로 만나는 딱 3곳!
1. **DTO 묶기**: `OrderDto.CreateRequest`, `OrderDto.Response` → **`static class` / `record`**
2. **스프링 테스트 전용 설정**: `@Configuration static class TestConfig { ... }`
3. **1회성 동작 전달**: 옛날 `new Comparator<>() { ... }` 익명 클래스 → 요즘엔 **람다**로 대체!

---

## 🧪 직접 따라 치는 실습: `LocalDateTime` & 중첩·내부·익명 클래스 비교

### 실습 A: `LocalDateTime` 포맷팅 & 익명 클래스 → 람다 맛보기
> 📁 파일 위치: `mid04/TimeAndAnonMain.java`

```java
package mid04;

import java.time.Duration;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class TimeAndAnonMain {

    interface Task {
        void run();
    }

    static void measureTime(Task task) {
        LocalDateTime start = LocalDateTime.now();
        task.run();
        LocalDateTime end = LocalDateTime.now();
        System.out.println("소요 시간: " + Duration.between(start, end).toMillis() + "ms");
    }

    public static void main(String[] args) {
        // 1. 날짜·시간 생성, 연산(불변!), 포맷팅
        LocalDateTime now = LocalDateTime.now();
        LocalDateTime expireAt = now.plusDays(7).plusHours(2);
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy년 MM월 dd일 HH:mm");

        System.out.println("현재 시각 = " + now.format(fmt));
        System.out.println("쿠폰 만료 = " + expireAt.format(fmt));
        System.out.println("오늘 날짜 = " + LocalDate.now());

        // 2. 익명 클래스로 1회성 코드 조각 전달
        measureTime(new Task() {
            @Override
            public void run() {
                System.out.println("익명 클래스로 주문 처리 중...");
            }
        });

        // 3. ✨ 미리보기: 위 익명 클래스를 람다(Lambda)로 1줄 단축!
        measureTime(() -> System.out.println("람다로 초간단 주문 처리 중!"));
    }
}
```

### 실습 B: `static class` vs 내부 `class` vs 익명 클래스 한눈에 비교하기
> 📁 파일 위치: `mid04/NestedDetailMain.java`

```java
package mid04;

public class NestedDetailMain {

    private final String instanceField = "바깥 인스턴스 변수";
    private static final String STATIC_FIELD = "바깥 static 변수";

    // 1. 정적 중첩 클래스 (독립적! ⭐ 실무 95%)
    static class StaticNested {
        void print() {
            System.out.println("[StaticNested] " + STATIC_FIELD);
            // System.out.println(instanceField); // ❌ 컴파일 에러! 바깥 인스턴스 모름!
        }
    }

    // 2. 내부 클래스 (바깥 인스턴스에 밧줄로 묶임!)
    class Inner {
        void print() {
            System.out.println("[Inner] " + instanceField + " / " + STATIC_FIELD); // ✅ 접근 가능!
        }
    }

    interface Greeter {
        void greet();
    }

    public static void main(String[] args) {
        // 1) static class: 바깥 객체 없이 바로 생성!
        StaticNested s = new StaticNested();
        s.print();

        // 2) non-static inner class: 반드시 바깥 객체(outer)를 먼저 만들어야 생성 가능!
        NestedDetailMain outer = new NestedDetailMain();
        Inner inner = outer.new Inner();
        inner.print();

        // 3) 익명 클래스: Greeter 구현체를 이름 없이 즉석 생성!
        Greeter anon = new Greeter() {
            @Override
            public void greet() {
                System.out.println("[익명 클래스] 안녕하세요!");
            }
        };
        anon.greet();

        // 4) 람다: 익명 클래스의 최신 축약 버전!
        Greeter lambda = () -> System.out.println("[람다] 안녕하세요!");
        lambda.greet();
    }
}
```

---

## 🔥 3. 심화 (Deep Dive): 글로벌 서비스의 타임존(`Instant` / `ZonedDateTime`) & 정적 중첩 클래스 이유

### 3-1. 한국·미국 사용자가 함께 쓰는 서비스라면?
- `LocalDateTime`에는 **타임존(서울인지 뉴욕인지) 정보가 없습니다!**
- 글로벌 서비스에서는 UTC 기준 절대 시각인 **`Instant`** 또는 타임존이 포함된 **`ZonedDateTime`**을 DB/서버에 저장하고, 프론트엔드 화면에 보여줄 때만 각 나라 시간대로 변환하는 것이 정석입니다.

### 3-2. 왜 내부 클래스에 `static`을 붙이라고 강조할까? (Effective Java 아이템 24)
- `static` 없는 내부 클래스는 눈에 안 보이게 **바깥 클래스의 참조값(`Outer.this`)을 몰래 들고 있습니다!**
- 그래서 바깥 객체는 이미 다 써서 버려야 하는데 내부 객체가 살아있으면 **GC가 바깥 객체를 영원히 못 지우는 메모리 누수**가 생깁니다! 특별한 이유가 없으면 무조건 **`static class`**로 선언하세요!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 날짜/시간은 불변 객체인 **`LocalDate`, `LocalDateTime`**을 사용하고, 연산 시 반드시 반환값을 변수에 담아야 한다.
2. 중첩 클래스는 메모리 누수 방지를 위해 **기본적으로 `static class`**를 사용한다.
3. **익명 클래스**는 1회성 인터페이스 구현체이며, 메서드가 1개뿐이면 **람다(`() -> ...`)**로 줄일 수 있다.

### 퀴즈
1. **Q1**: `LocalDate d = LocalDate.of(2026, 12, 9); d.plusDays(1);` 실행 후 `d`의 날짜는 12월 10일일까, 12월 9일일까?
2. **Q2**: 중첩 클래스를 만들 때 `static`을 붙이지 않으면 생길 수 있는 대표적인 문제는?

<details>
<summary>정답 및 해설 보기</summary>

1. **12월 9일**: `LocalDate`는 불변 객체이므로 `d = d.plusDays(1);`처럼 반환값을 받아야 변경된 날짜를 얻을 수 있습니다.
2. 내부 클래스가 바깥 클래스 인스턴스의 참조(`Outer.this`)를 숨겨서 들고 있게 되어 **GC가 바깥 객체를 수거하지 못하는 메모리 누수**가 발생할 수 있습니다.

</details>

---
👉 다음 강의: [5강. 예외 처리(Exception) 완전 정복](./05-exception-handling.md)

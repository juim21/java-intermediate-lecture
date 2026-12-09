# 3강. 래퍼(Wrapper) 클래스와 열거형(`Enum`)

> **한 줄 요약**: 기본형(`int`)은 객체가 아니라서 `null`도 못 담고 `List<int>`도 못 씁니다. 기본형을 객체로 포장한 **래퍼 클래스(`Integer`)**와, 문자열 오타 버그를 컴파일 단계에서 없애주는 **객체 지향 `Enum`**을 마스터합니다!

---

## 1. 래퍼(Wrapper) 클래스 & 오토박싱(Auto-Boxing)

| 기본형 | 래퍼 클래스 (객체!) | 왜 필요할까? |
| :--- | :--- | :--- |
| `int` | **`Integer`** | `List<Integer>` 컬렉션/제네릭에 담기 위해! |
| `long` | **`Long`** | DB PK(`private Long id;`)가 아직 저장 전 `null`일 수 있어서! |
| `double` | **`Double`** | `Double.parseDouble("3.14")` 같은 유용한 메서드 제공 |
| `boolean` | **`Boolean`** | 기본형에 없는 객체 기능(`equals`, `toString`) 사용 |

```java
// 오토박싱 (기본형 -> 래퍼 객체 자동 변환)
Integer boxed = 10;     // 내부적으로 Integer.valueOf(10) 실행!

// 오토언박싱 (래퍼 객체 -> 기본형 자동 변환)
int unboxed = boxed;    // 내부적으로 boxed.intValue() 실행!

// 문자열 -> 숫자 변환 (실무 단골!)
int num = Integer.parseInt("100");
```
> ⚠️ **언박싱 NPE 함정**: `Integer x = null; int y = x;` → `null`을 언박싱하려다 💥 **`NullPointerException`** 폭발!

---

## 2. ⭐ 객체 지향 열거형: `Enum` (단순 상수가 아니다!)

만약 회원 등급을 문자열 `"BASIC"`, `"GOLD"`, `"VIP"`로 받으면?
누군가 `"VPI"`나 `"vip"`라고 오타를 내도 컴파일이 통과하고, **할인이 0원 적용되는 버그**가 터집니다!

**`Enum`은 정해진 값만 받도록 컴파일러가 강제하는 '특별한 클래스'**입니다! 심지어 **필드와 메서드까지 직접 품을 수 있습니다!**

---

## 🧪 직접 따라 치는 실습: `if/else`가 0줄인 객체 지향 `Enum` 할인 계산기

> 📁 파일 위치: `mid03/GradeMain.java`

```java
package mid03;

public class GradeMain {

    // ✅ Enum이 자기 할인율과 계산 로직까지 직접 책임진다! (완벽한 캡슐화!)
    enum Grade {
        BASIC(10),
        GOLD(20),
        DIAMOND(30);

        private final int discountPercent; // Enum 전용 불변 필드!

        Grade(int discountPercent) {       // Enum 생성자는 자동으로 private!
            this.discountPercent = discountPercent;
        }

        public int discount(int price) {
            return price * discountPercent / 100;
        }
    }

    public static void main(String[] args) {
        int price = 10000;

        // Grade.values()로 모든 Enum 상수 순회!
        for (Grade grade : Grade.values()) {
            System.out.println(grade.name() + " 할인 금액 = " + grade.discount(price) + "원");
        }

        // 문자열 -> Enum 변환 (API 파라미터 받을 때 자주 사용!)
        Grade myGrade = Grade.valueOf("GOLD");
        System.out.println("GOLD 고객 결제액 = " + (price - myGrade.discount(price)) + "원");
    }
}
```
```text
BASIC 할인 금액 = 1000원
GOLD 할인 금액 = 2000원
DIAMOND 할인 금액 = 3000원
GOLD 고객 결제액 = 8000원
```
> 🤯 **놀라운 점**: 나중에 `VIP(40)` 등급이 추가되어도 **`if/else` 문 하나 고칠 필요 없이 `Enum`에 한 줄만 추가하면 끝!**

---

## 🔥 3. 심화 (Deep Dive): `Integer` 캐시 함정(`-128 ~ 127`) & `Enum` 비교

### 3-1. 왜 `Integer a = 100; Integer b = 100;`은 `a == b`가 `true`인데, `200`은 `false`일까?
- 자바는 자주 쓰이는 숫자 **`-128 ~ 127`**의 `Integer` 객체를 미리 캐싱(String Pool과 같은 원리!)해 두고 재사용합니다.
- 그래서 `100`은 `==`가 우연히 `true`가 나오지만, **`200`은 캐시 범위 밖이라 새 객체가 생성되어 `==`가 `false`**가 나옵니다!
- **절대 규칙**: `Integer`, `Long` 같은 래퍼 객체 비교도 무조건 **`.equals()`**를 쓰세요!

### 3-2. 반면 `Enum`은 `==` 비교가 안전하고 권장된다!
- `Enum` 상수(`Grade.VIP`)는 JVM 안에 **딱 1개씩만 생성되는 싱글톤**이므로, `grade == Grade.VIP`처럼 `==`로 비교해도 100% 안전하며 `grade`가 `null`이어도 NPE가 터지지 않습니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 래퍼 클래스(`Integer`, `Long`)는 기본형을 객체로 다루며, 비교할 때는 반드시 **`.equals()`**를 사용한다.
2. `Enum`은 **타입 안전성(오타 차단)**을 보장하며, 필드와 메서드를 직접 품어 `if/else`를 제거할 수 있다.
3. `Enum` 비교는 싱글톤이므로 **`==`**가 안전하다 (`null` 안전!).

### 퀴즈
1. **Q1**: `Integer a = 1000; Integer b = 1000;`일 때 `a == b`의 결과는?
2. **Q2**: `Grade.valueOf("SILVER")`를 호출했는데 `Grade`에 `SILVER`가 정의되어 있지 않으면 어떤 예외가 발생하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **`false`**: `-128 ~ 127` 캐시 범위 밖이므로 서로 다른 `Integer` 인스턴스가 생성됩니다. `a.equals(b)`를 써야 `true`가 됩니다!
2. **`IllegalArgumentException`**이 발생합니다.

</details>

---
👉 다음 강의: [4강. 날짜·시간(`java.time`)과 중첩·익명 클래스](./04-time-and-nested.md)

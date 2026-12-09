# 1강. `Object` 클래스와 동등성 (`toString`, `equals`)

> **한 줄 요약**: 자바의 모든 클래스는 알게 모르게 **`Object` 클래스를 상속**받습니다! 객체를 보기 좋게 출력하는 **`toString()`**과, 주소가 아닌 내용물로 비교하는 **`equals()`**가 실무 자바의 기초 체력입니다.

---

## 1. 모든 클래스의 최상위 부모: `java.lang.Object`

우리가 `public class Member {}`라고만 적으면, 자바 컴파일러가 눈에 안 보이게 **`extends Object`**를 자동으로 붙여줍니다!
- **덕분에 가능한 2가지**:
  1. 모든 객체가 공통으로 필요한 기능(`toString()`, `equals()`, `hashCode()`, `getClass()`)을 공짜로 물려받음!
  2. `Object` 타입 변수에는 세상 모든 자바 객체를 다 담을 수 있음 (`Object obj = new Member();`).

---

## 2. 동일성(`==`) vs 동등성(`equals()`) — 초보자 필수 구분!

### 💵 일상 비유: 1만 원권 지폐 2장
- **동일성(`==`)**: *"물리적으로 완전히 똑같은 1장(같은 메모리 주소 `x001`)인가?"*
- **동등성(`equals()`)**: *"서로 다른 지폐지만, 논리적 가치(내용물: 회원 ID)가 같은가?"*

> ⚠️ `Object`가 기본으로 제공하는 `equals()`는 내부가 그냥 `return (this == obj);`입니다!
> 따라서 **내용물(예: `id`)로 비교하고 싶다면 반드시 `equals()`를 오버라이딩**해야 합니다!

---

## 🧪 직접 따라 치는 실습: `toString()`과 `equals()` 오버라이딩

> 📁 파일 위치: `mid01/UserMain.java` (IntelliJ 단축키 `Cmd + N` → `toString()`, `equals() and hashCode()` 자동 생성도 해보세요!)

```java
package mid01;

import java.util.Objects;

public class UserMain {
    static class User {
        private final String id;
        private final String name;

        public User(String id, String name) {
            this.id = id;
            this.name = name;
        }

        // 1. 객체 정보를 사람이 읽기 쉽게 출력!
        @Override
        public String toString() {
            return "User{id='" + id + "', name='" + name + "'}";
        }

        // 2. id가 같으면 논리적으로 같은 회원으로 판단!
        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof User user)) return false;
            return Objects.equals(id, user.id);
        }

        // 3. equals()를 재정의하면 hashCode()도 반드시 함께 재정의! (8강 HashSet 핵심!)
        @Override
        public int hashCode() {
            return Objects.hash(id);
        }
    }

    public static void main(String[] args) {
        User u1 = new User("id-100", "김자바");
        User u2 = new User("id-100", "김자바");

        System.out.println("u1 출력 = " + u1);                   // toString() 자동 호출!
        System.out.println("동일성(==) = " + (u1 == u2));        // false (서로 다른 객체!)
        System.out.println("동등성(equals) = " + u1.equals(u2)); // true (id가 같음!)
    }
}
```
```text
u1 출력 = User{id='id-100', name='김자바'}
동일성(==) = false
동등성(equals) = true
```

---

## 🔥 3. 심화 (Deep Dive): 왜 `equals()`를 고치면 `hashCode()`도 꼭 같이 고쳐야 할까?

> **자바의 절대 약속**: *"두 객체의 `equals()`가 `true`이면, 두 객체의 `hashCode()` 숫자도 반드시 같아야 한다!"*

- 나중에 8~9강에서 배울 `HashSet`, `HashMap`은 객체를 찾을 때 **`hashCode()` 숫자를 먼저 보고 사물함 번호를 찾은 뒤**, 그 안에서 `equals()`로 확인합니다!
- 만약 `equals()`만 재정의하고 `hashCode()`를 안 고치면, `u1`과 `u2`가 `equals() == true`인데도 **서로 다른 사물함에 들어가 버려서 `HashSet` 중복 제거가 깨지고 `HashMap.get(u2)`가 `null`을 반환**하는 대형 버그가 터집니다!
- **실무 팁**: 직접 손으로 짜지 말고 **IntelliJ 자동 생성(`Cmd + N`)** 또는 **Java `record`**(자동 생성!)를 사용하세요!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. `==`는 **참조 주소 비교(동일성)**, `equals()`는 **논리적 내용 비교(동등성)**다.
2. `System.out.println(obj)`는 내부적으로 `obj.toString()`을 자동 호출한다.
3. `equals()`를 오버라이딩할 때는 반드시 **`hashCode()`도 세트로 함께** 오버라이딩한다.

### 퀴즈
1. **Q1**: `User` 클래스에 `equals()`를 오버라이딩하지 않고 `new User("1").equals(new User("1"))`을 실행하면 `true`일까 `false`일까?
2. **Q2**: `Objects.equals(a, b)`를 `a.equals(b)` 대신 쓰면 어떤 장점이 있는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **`false`**: 기본 `Object.equals()`는 `==`(참조 주소 비교)로 동작하므로 서로 다른 두 인스턴스는 `false`가 됩니다.
2. `a`가 **`null`이어도 `NullPointerException`이 터지지 않고 안전하게 비교**해 줍니다!

</details>

---
👉 다음 강의: [2강. 불변 객체(Immutable Object)와 `String`](./02-immutable-and-string.md)

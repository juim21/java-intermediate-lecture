# 2강. 불변 객체(Immutable Object)와 `String`

> **한 줄 요약**: 여러 변수가 같은 객체를 공유할 때 한쪽에서 값을 바꿔버리는 **사이드 이펙트**를 막는 궁극의 해법이 **불변 객체**입니다! 자바에서 가장 유명한 불변 객체인 **`String`의 동작 원리와 `StringBuilder`**까지 한 번에 마스터합니다.

---

## 1. 공유 참조의 비극 → 불변 객체로 해결!

```java
// ❌ 가변 객체(Mutable): a와 b가 같은 Address를 공유!
Address a = new Address("서울");
Address b = a;
b.setCity("부산"); // b만 이사하려고 했는데... a도 부산으로 바뀌어버림!! 💥
```

### ✅ 해결책: 값을 바꿀 수 없는 불변 객체 (`ImmutableAddress`)
1. 모든 필드에 **`private final`**을 붙인다.
2. 값을 바꾸는 **`setXxx()` 메서드를 아예 만들지 않는다!**
3. 값을 변경해야 할 때는 기존 객체를 건드리지 않고 **새 객체를 만들어 반환(`withCity`)**한다!

```java
public class ImmutableAddress {
    private final String city;

    public ImmutableAddress(String city) { this.city = city; }
    public String getCity() { return city; }

    // ✅ 기존 객체(this)는 그대로 두고 새 객체를 반환! (반환값을 꼭 받아 써야 함!)
    public ImmutableAddress withCity(String newCity) {
        return new ImmutableAddress(newCity);
    }
}
```

---

## 2. `String` 클래스의 비밀: 불변성과 문자열 풀(String Pool)

`String`은 대표적인 **불변 객체**입니다!
```java
String str = "hello";
str.concat(" java"); // ❌ 반환값을 안 받으면 아무 일도 안 일어남! str은 여전히 "hello"!
str = str.concat(" java"); // ✅ 새로 만들어진 문자열을 다시 받아야 함!
```

### ⚠️ 문자열 비교는 무조건 `equals()`! (`==` 절대 금지!)
```java
String s1 = "hello";               // 리터럴 -> 문자열 풀(String Pool)에 1개만 저장 후 공유!
String s2 = "hello";               // s1과 같은 풀의 주소(x001)를 재사용!
String s3 = new String("hello");   // 힙에 강제로 새 객체(x002) 생성!

System.out.println(s1 == s2);      // true (우연히 풀을 공유해서!)
System.out.println(s1 == s3);      // 💥 false! (주소가 다름!)
System.out.println(s1.equals(s3)); // ✅ true! (항상 내용 비교!)
```

---

## 🧪 직접 따라 치는 실습: 반복문 `+` vs `StringBuilder` 성능 비교

`String`은 불변이라서 반복문 안에서 `result += "a"`를 10만 번 하면 **중간 문자열 쓰레기 객체가 10만 개** 생성되어 엄청 느려집니다!
반복해서 문자열을 조립할 때는 가변 문자열 도구인 **`StringBuilder`**를 쓰세요!

> 📁 파일 위치: `mid02/StringPerfMain.java`

```java
package mid02;

public class StringPerfMain {
    public static void main(String[] args) {
        int loop = 50_000;

        // 1. 일반 String + 반복 (불변 객체를 매번 새로 생성!)
        long t1 = System.currentTimeMillis();
        String s = "";
        for (int i = 0; i < loop; i++) {
            s += "a";
        }
        long t2 = System.currentTimeMillis();
        System.out.println("String += 소요 시간: " + (t2 - t1) + "ms");

        // 2. StringBuilder (내부 배열에 이어 붙이기 -> 압도적 속도!)
        long t3 = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < loop; i++) {
            sb.append("a");
        }
        String result = sb.toString();
        long t4 = System.currentTimeMillis();
        System.out.println("StringBuilder 소요 시간: " + (t4 - t3) + "ms (길이=" + result.length() + ")");
    }
}
```
```text
String += 소요 시간: 250~600ms
StringBuilder 소요 시간: 1~3ms (약 100배 이상 빠름!)
```

---

## 🔥 3. 심화 (Deep Dive): `String`은 왜 하필 '불변'으로 설계됐을까?

1. **문자열 풀(String Pool) 메모리 절약**: `"SEOUL"`이라는 문자열을 변수 1,000개가 같이 가리키며 메모리를 아끼는데, 만약 가변이었다면 한 명이 `"BUSAN"`으로 바꿀 때 나머지 999명이 전부 망가집니다! 불변이기 때문에 안전하게 공유할 수 있습니다.
2. **보안**: DB 접속 URL, 파일 경로, 비밀번호 등이 실행 도중 몰래 변조되는 것을 막습니다.
3. **`HashMap` 키의 안정성**: `String`이 불변이라 `hashCode()` 값이 평생 바뀌지 않으며, 심지어 한 번 계산한 해시코드를 내부에 캐싱해 엄청 빠르게 동작합니다!
4. **참고**: `StringBuilder`(단일 스레드용·빠름) vs `StringBuffer`(동기화 적용·멀티스레드용·느림) → 실무 지역 변수에서는 99% **`StringBuilder`** 사용!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 불변 객체는 `private final` 필드 + Setter 제거 + 변경 시 새 객체 반환으로 **공유 참조 사이드 이펙트를 원천 차단**한다.
2. `String` 비교는 리터럴이든 `new`든 고민하지 말고 **무조건 `.equals()`**를 사용한다.
3. 반복문에서 문자열을 많이 합칠 때는 반드시 **`StringBuilder`**를 사용한다.

### 퀴즈
1. **Q1**: `String s = "  hello  "; s.trim(); System.out.println(s);`를 실행하면 공백이 제거된 `"hello"`가 출력될까?
2. **Q2**: 단순 문자열 2~3개를 한 줄로 합칠 때(`"안녕 " + name + "님"`)도 꼭 `StringBuilder`를 직접 써야 할까?

<details>
<summary>정답 및 해설 보기</summary>

1. **아니요!** `String`은 불변이므로 `s.trim()`은 새 문자열을 반환할 뿐 원래 `s`를 바꾸지 않습니다. `s = s.trim();`으로 결과를 받아야 합니다.
2. **아니요!** 한 줄의 `+` 연산은 자바 컴파일러가 알아서 `StringBuilder` / `StringConcatFactory`로 최적화해 줍니다. **`for` / `while` 반복문 안에서 누적 연결할 때만** 직접 `StringBuilder`를 쓰시면 됩니다!

</details>

---
👉 다음 강의: [3강. 래퍼(Wrapper) 클래스와 열거형(`Enum`)](./03-wrapper-and-enum.md)

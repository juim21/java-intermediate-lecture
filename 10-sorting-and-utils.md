# 10강. 컬렉션 정렬(`Comparable`, `Comparator`)과 불변 컬렉션

> **한 줄 요약**: 가격순·이름순·최신순으로 데이터를 정렬하는 두 가지 도구 **`Comparable`(기본 정렬)**과 **`Comparator`(커스텀 정렬)**, 그리고 외부에서 실수로 리스트를 수정하지 못하게 막는 **불변 컬렉션(`List.of()`)**을 익힙니다!

---

## 1. `Comparable` vs `Comparator` (10초 비교!)

| 구분 | `Comparable<T>` | `Comparator<T>` ⭐ |
| :--- | :--- | :--- |
| **역할** | 객체 자체의 **기본(자연) 정렬 기준 1개** | 외부에서 끼워 넣는 **다양한 맞춤 정렬 기준 여러 개** |
| **메서드** | `compareTo(T o)` | `compare(T o1, T o2)` |
| **비유** | 학생들의 기본 번호순 줄 세우기 | "키순으로 줄 서!", "성적순으로 줄 서!" (상황별 기준 교체) |

### 정렬 반환값 공식 (이것만 알면 끝!)
- **음수 (`< 0`)**: 내가 더 작음 (앞으로!)
- **0 (`== 0`)**: 둘이 같음
- **양수 (`> 0`)**: 내가 더 큼 (뒤로!)
→ 직접 `a - b` 빼지 말고(오버플로우 위험!), **`Integer.compare(a, b)`**나 **`Comparator.comparing(...)`**을 쓰세요!

---

## 2. 불변 컬렉션 (`List.of`, `Set.of`, `Map.of`)

Java 9+에서 추가된 초간편 팩토리 메서드!
```java
List<String> fixed = List.of("아메리카노", "라떼"); // ✅ 불변 리스트 생성!
// fixed.add("모카"); // 💥 UnsupportedOperationException 발생! (수정 원천 차단!)

// 수정이 필요하면 가변 ArrayList로 감싸서 복사!
List<String> mutable = new ArrayList<>(fixed);
mutable.add("모카"); // ✅ OK!
```

---

## 🧪 직접 따라 치는 실습: 메뉴 가격순 → 이름순 다중 정렬 마스터

> 📁 파일 위치: `mid10/SortMain.java`

```java
package mid10;

import java.util.*;

public class SortMain {

    // 기본 정렬(Comparable): 가격 오름차순!
    record Menu(String name, int price) implements Comparable<Menu> {
        @Override
        public int compareTo(Menu other) {
            return Integer.compare(this.price, other.price);
        }
    }

    public static void main(String[] args) {
        List<Menu> menus = new ArrayList<>(List.of(
                new Menu("카페라떼", 5000),
                new Menu("아메리카노", 4500),
                new Menu("바닐라라떼", 5000),
                new Menu("에스프레소", 4000)
        ));

        // 1. 기본 정렬 (Comparable: 가격 오름차순)
        menus.sort(null);
        System.out.println("1. 가격 오름차순: " + menus);

        // 2. ⭐ 실무 최강: Comparator 체이닝 (가격 내림차순 -> 가격 같으면 이름 오름차순!)
        menus.sort(
                Comparator.comparingInt(Menu::price).reversed()
                          .thenComparing(Menu::name)
        );
        System.out.println("2. 가격 높은순(동률 시 이름순): " + menus);
    }
}
```
```text
1. 가격 오름차순: [Menu[name=에스프레소, price=4000], Menu[name=아메리카노, price=4500], Menu[name=카페라떼, price=5000], Menu[name=바닐라라떼, price=5000]]
2. 가격 높은순(동률 시 이름순): [Menu[name=바닐라라떼, price=5000], Menu[name=카페라떼, price=5000], Menu[name=아메리카노, price=4500], Menu[name=에스프레소, price=4000]]
```

---

## 🔥 3. 심화 (Deep Dive): `Arrays.asList()` vs `List.of()`의 미묘한 차이!

초보자가 자주 헷갈리는 두 가지 리스트 생성법입니다:
- **`Arrays.asList("A", "B")`**: 크기는 고정(`add`/`remove` ❌)이지만, **`set(0, "Z")`로 요소 교체는 가능!** (`null` 요소 허용)
- **`List.of("A", "B")`**: **완전 불변!** (`add`, `remove`, `set` 모두 ❌, `null` 요소도 ❌)
- **실무 결론**: 특별한 이유가 없다면 **항상 `List.of()`**를 쓰고, 수정이 필요하면 `new ArrayList<>(List.of(...))`로 감싸 쓰세요!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 기본 정렬은 `Comparable`, 상황별 커스텀 정렬은 **`Comparator.comparing(...).thenComparing(...)`**을 쓴다.
2. `List.of()`, `Set.of()`, `Map.of()`는 수정 불가능한 **완전 불변 컬렉션**을 만든다.

### 퀴즈
1. **Q1**: `List<String> list = List.of("A", "B"); list.add("C");`를 실행하면 어떤 예외가 발생하는가?
2. **Q2**: 정렬 기준에서 `this.price - other.price` 대신 `Integer.compare(this.price, other.price)`를 쓰는 것이 더 안전한 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. **`UnsupportedOperationException`**이 발생합니다! (`List.of()`는 불변 리스트이기 때문)
2. 큰 양수와 큰 음수를 뺄 때 **정수 오버플로우(Overflow)**가 발생해 부호가 뒤집히는 버그를 방지할 수 있기 때문입니다!

</details>

---
👉 다음 강의: [11강. 람다(Lambda) · 스트림(Stream) · `Optional` 실전 핵심](./11-lambda-stream-optional.md)

# 8강. 해시(Hash) 알고리즘과 `Set` (`HashSet`, `LinkedHashSet`, `TreeSet`)

> **한 줄 요약**: 데이터 100만 개 중에 `"아메리카노"`가 있는지 찾을 때, `List`는 처음부터 끝까지 100만 번 뒤져야($O(n)$) 하지만, **`HashSet`은 '해시 인덱스' 계산 단 1번($O(1)$) 만에 즉시 찾아냅니다!**

---

## 1. 해시(Hash) 알고리즘 10초 이해 (사물함 번호 계산기!)

### 🗄️ 일상 비유: 사물함 10칸(0~9번)에 데이터 넣기
1. `"아메리카노"`의 고유 숫자(`hashCode()`)를 구합니다 → 예: `1543`
2. 사물함 개수(10)로 나눈 나머지(**`1543 % 10 = 3`**)를 계산합니다! → **3번 사물함**에 쏙 보관!
3. 나중에 `"아메리카노"`가 있는지 찾을 때? 0번부터 안 뒤지고 **바로 `1543 % 10 = 3`번 사물함만 열어보면 $O(1)$ 만에 끝!**

### 💥 해시 충돌(Hash Collision)은 어떻게 해결할까?
우연히 `"카페라떼"`도 나머지가 `3`이 나오면?
→ 걱정 마세요! **3번 사물함 안에 작은 연결 리스트(버킷)로 나란히 담아두고**, 찾을 때 그 3번 칸 안의 몇 개만 **`equals()`**로 비교합니다! (평균 $O(1)$ 유지!)

---

## 2. `Set` 구현체 3대장 비교 (중복 절대 불가!)

| 구현체 | 순서 보장 | 검색/추가 속도 | 언제 쓰나요? |
| :--- | :---: | :---: | :--- |
| **`HashSet`** ⭐ | ❌ (무작위) | **⚡ $O(1)$** | **기본 선택!** 중복 제거, 존재 여부 초고속 확인 |
| **`LinkedHashSet`** | ✅ **입력 순서** 유지 | ⚡ $O(1)$ | 중복 제거하면서 **넣은 순서 그대로** 출력하고 싶을 때 |
| **`TreeSet`** | ✅ **값 크기 정렬** | 🟢 $O(\log n)$ | 중복 제거 + **자동 오름차순 정렬**이 필요할 때 |

---

## 🧪 직접 따라 치는 실습: 3종 `Set` 비교 + `hashCode()` 누락 시 터지는 버그 체험!

> 📁 파일 위치: `mid08/SetAndHashMain.java`

```java
package mid08;

import java.util.*;

public class SetAndHashMain {

    // ❌ equals와 hashCode를 안 고친 나쁜 클래스
    static class BadMember {
        String id;
        BadMember(String id) { this.id = id; }
        @Override public String toString() { return "Bad(" + id + ")"; }
    }

    // ✅ Java record는 equals()와 hashCode()를 자동 완벽 구현해 줍니다!
    record GoodMember(String id) {}

    public static void main(String[] args) {
        // 1. 3종 Set 비교
        List<String> input = List.of("C", "B", "A", "1", "2", "A", "B");
        System.out.println("HashSet       (순서 X): " + new HashSet<>(input));
        System.out.println("LinkedHashSet (입력순): " + new LinkedHashSet<>(input));
        System.out.println("TreeSet       (정렬순): " + new TreeSet<>(input));

        // 2. hashCode/equals 누락 버그 체험!
        Set<BadMember> badSet = new HashSet<>();
        badSet.add(new BadMember("id-1"));
        badSet.add(new BadMember("id-1")); // 💥 똑같은 id-1인데 중복 제거 안 됨!!
        System.out.println("💥 BadMember Set 크기 = " + badSet.size() + " -> " + badSet);

        // 3. 정상 동작 (equals + hashCode 구현됨!)
        Set<GoodMember> goodSet = new HashSet<>();
        goodSet.add(new GoodMember("id-1"));
        goodSet.add(new GoodMember("id-1")); // ✅ 중복 완벽 차단!
        System.out.println("✅ GoodMember Set 크기 = " + goodSet.size() + " -> " + goodSet);
    }
}
```
```text
HashSet       (순서 X): [A, 1, B, 2, C]
LinkedHashSet (입력순): [C, B, A, 1, 2]
TreeSet       (정렬순): [1, 2, A, B, C]
💥 BadMember Set 크기 = 2 -> [Bad(id-1), Bad(id-1)]
✅ GoodMember Set 크기 = 1 -> [GoodMember[id=id-1]]
```

---

## 🔥 3. 심화 (Deep Dive): `HashSet`의 내부 비밀 & Load Factor(0.75)

1. **`HashSet`의 정체는 사실 `HashMap`이다!**
   - 자바 내부 소스(`HashSet.java`)를 열어보면 `private transient HashMap<E, Object> map;`이 들어 있습니다! `Set`에 넣은 값을 `HashMap`의 **Key**에 넣고, Value 자리에는 의미 없는 더미 상수(`PRESENT`)를 채워 넣는 구조입니다.
2. **자동 확장(Rehashing)**: 사물함이 **75%(Load Factor = 0.75)** 이상 차면 충돌이 많아져 느려지므로, 자바가 자동으로 사물함 크기를 **2배로 늘리고 모든 데이터의 위치를 재배치**해 항상 $O(1)$ 속도를 지킵니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 해시 알고리즘은 **`hashCode() % capacity`**로 사물함 번호를 즉시 계산해 평균 **$O(1)$** 속도로 데이터를 찾는다.
2. **기본은 `HashSet`**, 입력 순서 유지가 필요하면 **`LinkedHashSet`**, 자동 정렬은 **`TreeSet`**을 쓴다.
3. 직접 만든 객체를 `HashSet`에 넣으려면 반드시 **`equals()`와 `hashCode()`를 함께 구현**(또는 `record` 사용)해야 한다!

### 퀴즈
1. **Q1**: `BadMember` 클래스에 `equals()`만 오버라이딩하고 `hashCode()`는 오버라이딩하지 않은 채 `HashSet`에 같은 `id` 객체 2개를 넣으면 중복이 제거될까?
2. **Q2**: 중복을 제거하면서 동시에 사용자가 입력한 순서 그대로 출력하려면 어떤 `Set`을 써야 하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **제거되지 않습니다!** `Object`의 기본 `hashCode()`는 메모리 주소 기반이라 두 객체가 서로 다른 해시코드(다른 사물함)에 배정되어, 아예 `equals()` 비교 기회조차 얻지 못합니다!
2. **`LinkedHashSet`**입니다.

</details>

---
👉 다음 강의: [9강. `Map`과 `Stack` / `Queue` / `Deque`](./09-map-and-deque.md)

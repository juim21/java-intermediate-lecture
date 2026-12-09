# 7강. 컬렉션 프레임워크 입문과 `List` (`ArrayList` vs `LinkedList`)

> **한 줄 요약**: 자바 컬렉션 프레임워크는 크게 **순서 있는 `List` · 중복 없는 `Set` · 키-값 쌍 `Map`** 3대장으로 나뉩니다! 먼저 가장 많이 쓰는 `List`의 두 구현체 **`ArrayList`와 `LinkedList`**의 차이점을 완벽히 비교합니다.

---

## 1. 자바 컬렉션 프레임워크 전체 지도 🗺️

```mermaid
flowchart TD
    COL["Collection (인터페이스)"] --> L["List (순서 O, 중복 O)"]
    COL --> S["Set (순서 X, 중복 X)"]
    COL --> Q["Queue / Deque (선입선출 / 양방향)"]
    L -.-> AL["ArrayList ⭐"]
    L -.-> LL["LinkedList"]
    S -.-> HS["HashSet ⭐"]
    S -.-> LHS["LinkedHashSet"]
    S -.-> TS["TreeSet"]
    Q -.-> AD["ArrayDeque ⭐"]

    M["Map (별도 인터페이스: Key-Value 쌍)"] -.-> HM["HashMap ⭐"]
    M -.-> LHM["LinkedHashMap"]
    M -.-> TM["TreeMap"]
```

---

## 2. `ArrayList` vs `LinkedList` — 구조와 성능(빅오) 비교

### 🚃 일상 비유: 아파트 호수 vs 기차 객차 연결
- **`ArrayList` (내부 = 배열)**: 메모리에 방이 0호, 1호, 2호... **나란히 딱 붙어 있음!**
  - "500번 방 바로 찾아가!" → 계산 1번 만에 즉시 도착 (**$O(1)$ 초고속!**)
  - 맨 앞에 새 방 끼워 넣기 → 뒤에 있는 500명 전부 한 칸씩 밀어야 함 (**$O(n)$ 느림**)
  - 공간이 꽉 차면? 자동으로 **1.5배 큰 새 배열**을 만들어 이사!
- **`LinkedList` (내부 = 노드 사슬)**: 각 데이터가 **앞/뒤 노드의 주소만 화살표로 연결!**
  - 맨 앞에 끼워 넣기 → 화살표 2개만 바꾸면 끝 (**$O(1)$ 빠름**)
  - "500번 방 찾아가!" → 0번부터 화살표 타고 500번 걸어가야 함 (**$O(n)$ 느림**)

| 연산 | `ArrayList` ⭐ | `LinkedList` |
| :--- | :---: | :---: |
| **인덱스 조회 (`get(i)`)** | **⚡ $O(1)$** | 🐢 $O(n)$ |
| **맨 뒤 추가 (`add(e)`)** | **⚡ $O(1)$** *(평균)* | ⚡ $O(1)$ |
| **맨 앞 추가/삭제 (`add(0, e)`)** | 🐢 $O(n)$ | **⚡ $O(1)$** |
| **검색 (`contains(e)`)** | $O(n)$ | $O(n)$ |

---

## 🧪 직접 따라 치는 실습: `ArrayList` vs `LinkedList` 속도 대결!

> 📁 파일 위치: `mid07/ListPerfMain.java`

```java
package mid07;

import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;

public class ListPerfMain {
    public static void main(String[] args) {
        int size = 50_000;
        List<Integer> arrayList = new ArrayList<>();
        List<Integer> linkedList = new LinkedList<>();

        // 1. 맨 앞 추가 대결 (LinkedList 승!)
        measure("ArrayList  맨 앞 추가", () -> { for (int i = 0; i < size; i++) arrayList.add(0, i); });
        measure("LinkedList 맨 앞 추가", () -> { for (int i = 0; i < size; i++) linkedList.add(0, i); });

        // 2. 인덱스 조회 대결 (ArrayList 압승!)
        measure("ArrayList  인덱스 조회", () -> { for (int i = 0; i < 10_000; i++) arrayList.get(size / 2); });
        measure("LinkedList 인덱스 조회", () -> { for (int i = 0; i < 10_000; i++) linkedList.get(size / 2); });
    }

    static void measure(String label, Runnable task) {
        long start = System.currentTimeMillis();
        task.run();
        long end = System.currentTimeMillis();
        System.out.println(label + ": " + (end - start) + "ms");
    }
}
```
```text
ArrayList  맨 앞 추가: 120ms
LinkedList 맨 앞 추가: 3ms
ArrayList  인덱스 조회: 1ms
LinkedList 인덱스 조회: 350ms
```

---

## 🔥 3. 심화 (Deep Dive): 실무에서 99% `ArrayList`를 쓰는 진짜 이유!

- 이론상 중간 삽입이 많으면 `LinkedList`가 좋을 것 같지만, **실무에서는 99% `ArrayList`를 씁니다!**
  1. **CPU 캐시 지역성 (Cache Locality)**: `ArrayList`는 메모리에 데이터가 연속으로 붙어 있어서 CPU가 한 덩어리를 통째로 고속 캐시에 올려 읽어 엄청 빠릅니다. 반면 `LinkedList`는 힙 여기저기에 노드가 흩어져 있어 캐시 미스가 계속 납니다!
  2. **대부분의 백엔드 작업은 맨 뒤 `add()` + 전체 순회/조회**입니다.
  3. 정말 앞뒤 추가/삭제가 잦다면 `LinkedList` 대신 **9강의 `ArrayDeque`**를 쓰는 게 훨씬 빠릅니다!
- **습관**: 선언할 때는 항상 인터페이스 타입 **`List<String> list = new ArrayList<>();`**로 선언해 다형성을 유지하세요!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. `List`는 **순서가 있고 중복을 허용**하는 자료구조다.
2. `ArrayList`는 인덱스 조회와 맨 뒤 추가가 $O(1)$이고, `LinkedList`는 맨 앞 추가/삭제가 $O(1)$이다.
3. 실무에서는 **기본적으로 `List<T> list = new ArrayList<>()`**를 선택한다.

### 퀴즈
1. **Q1**: 10만 개의 데이터가 들어 있는 `LinkedList`에서 `list.get(50000)`을 호출하면 왜 `ArrayList`보다 훨씬 느릴까?
2. **Q2**: `ArrayList<String> list = new ArrayList<>()` 대신 `List<String> list = new ArrayList<>()`로 선언하는 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. `LinkedList`는 배열 인덱스로 바로 점프할 수 없고, 맨 앞(또는 맨 뒤) 노드부터 참조 화살표를 타고 **5만 번 순차 이동($O(n)$)**해야 하기 때문입니다.
2. **인터페이스(역할)에 의존**함으로써(DIP), 나중에 구현체를 바꾸더라도 나머지 코드 변경을 최소화하기 위해서입니다.

</details>

---
👉 다음 강의: [8강. 해시(Hash) 알고리즘과 `Set` (`HashSet`, `LinkedHashSet`, `TreeSet`)](./08-hash-and-set.md)

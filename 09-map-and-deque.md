# 9강. `Map`과 `Stack` / `Queue` / `Deque`

> **한 줄 요약**: 실무 백엔드에서 `List` 다음으로 가장 많이 쓰는 **`HashMap`**(Key-Value 초고속 검색)과, 후입선출(`Stack`)·선입선출(`Queue`)을 **하나의 초고속 클래스로 끝내는 `ArrayDeque`**를 익힙니다!

---

## 1. `Map` (키-값 쌍 저장소) 핵심 특징

- **Key**: 중복 불가! (같은 Key로 `put`하면 기존 Value를 덮어씀) — 내부 구조가 `HashSet`과 똑같은 해시 테이블($O(1)$)!
- **Value**: 중복 허용!
- **3대 구현체**: `HashMap` ⭐ (기본, $O(1)$) · `LinkedHashMap` (입력 순서 유지) · `TreeMap` (Key 정렬, $O(\log n)$)

### ⭐ 실무 최애 메서드 3가지
1. `map.getOrDefault(key, 0)`: 키가 없으면 `null` 대신 기본값 `0` 반환! (단어·주문 수 카운팅에 최강!)
2. `map.putIfAbsent(key, val)`: 키가 **없을 때만** 저장!
3. `map.entrySet()`: Key와 Value를 **한 번에** 꺼내 순회!

---

## 2. `Stack` · `Queue` · `Deque` (데크)

- **Stack (LIFO: 후입선출)**: 팬케이크 쌓기 — 나중에 올린 걸 먼저 꺼냄 (`push`, `pop`) — 예: 브라우저 뒤로가기, 실행 취소(Ctrl+Z)
- **Queue (FIFO: 선입선출)**: 카페 줄 서기 — 먼저 온 손님 먼저 응대 (`offer`, `poll`) — 예: 주문 대기열, 작업 큐
- **Deque (Double Ended Queue)**: **양쪽 끝에서 넣고 빼기 모두 가능!** → **스택과 큐 역할을 혼자 다 함!**

> ⚠️ **실무 철칙: 자바의 옛날 `Stack` 클래스는 절대 쓰지 마세요!**
> `java.util.Stack`은 구식 동기화 클래스(`Vector`)를 상속해 너무 느립니다!
> **스택이든 큐든 무조건 `Deque<T> deque = new ArrayDeque<>();`**를 쓰세요! (배열 기반 원형 큐라 압도적으로 빠릅니다!)

---

## 🧪 직접 따라 치는 실습: `HashMap` 메뉴 주문 집계 & `ArrayDeque` 스택/큐 활용

> 📁 파일 위치: `mid09/MapAndDequeMain.java`

```java
package mid09;

import java.util.*;

public class MapAndDequeMain {
    public static void main(String[] args) {
        // 1. HashMap + getOrDefault로 메뉴별 주문 수 초간단 집계!
        List<String> orders = List.of("아메리카노", "라떼", "아메리카노", "라떼", "아메리카노", "초코");
        Map<String, Integer> countMap = new HashMap<>();

        for (String menu : orders) {
            countMap.put(menu, countMap.getOrDefault(menu, 0) + 1);
        }

        for (Map.Entry<String, Integer> entry : countMap.entrySet()) {
            System.out.println(entry.getKey() + " : " + entry.getValue() + "잔");
        }

        // 2. ArrayDeque를 Stack(LIFO)으로 쓰기: push / pop
        Deque<String> stack = new ArrayDeque<>();
        stack.push("1페이지");
        stack.push("2페이지");
        stack.push("3페이지");
        System.out.println("뒤로가기(Stack pop) = " + stack.pop()); // 3페이지!

        // 3. ArrayDeque를 Queue(FIFO)로 쓰기: offer / poll
        Deque<String> queue = new ArrayDeque<>();
        queue.offer("손님A");
        queue.offer("손님B");
        System.out.println("먼저 입장(Queue poll) = " + queue.poll()); // 손님A!
    }
}
```
```text
초코 : 1잔
라떼 : 2잔
아메리카노 : 3잔
뒤로가기(Stack pop) = 3페이지
먼저 입장(Queue poll) = 손님A
```

---

## 🔥 3. 심화 (Deep Dive): Java 8 `HashMap`의 진화 — 레드-블랙 트리 전환!

- 만약 해시 충돌이 심하게 일어나서 한 버킷(사물함)에 데이터가 1,000개 몰리면, 연결 리스트 탐색이 $O(n)$으로 느려집니다!
- **Java 8+의 똑똑한 방어**: 한 버킷에 노드가 **8개 이상** 쌓이면, `HashMap`이 자동으로 그 버킷의 내부 구조를 연결 리스트에서 **균형 이진 탐색 트리(Red-Black Tree)**로 바꿔 최악의 경우에도 **$O(\log n)$** 속도를 지켜냅니다!
- **멀티스레드 환경**: 웹 서버에서 여러 스레드가 동시에 `HashMap`에 `put()`하면 데이터가 깨지므로, 반드시 **`ConcurrentHashMap`**을 사용하세요!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. `Map`은 Key 중복 불가, Value 중복 허용이며 **기본은 `HashMap`**, 멀티스레드 환경은 **`ConcurrentHashMap`**을 쓴다.
2. `getOrDefault(key, 0)`으로 카운팅/집계 코드를 1줄로 줄일 수 있다.
3. 구식 `Stack` 클래스 대신 **스택·큐 모두 `ArrayDeque`**를 사용하는 것이 자바 공식 권장이다.

### 퀴즈
1. **Q1**: `HashMap`에 이미 존재하는 Key `"아메리카노"`로 새 Value `5000`을 `put`하면 예외가 발생할까, 기존 값이 덮어씌워질까?
2. **Q2**: 자바 공식 문서에서 `java.util.Stack` 대신 어떤 클래스를 사용하라고 권장하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. 예외가 발생하지 않고 **기존 Value가 새 값(`5000`)으로 덮어씌워집니다.**
2. **`ArrayDeque`** (`Deque<T> stack = new ArrayDeque<>()`)입니다.

</details>

---
👉 다음 강의: [10강. 컬렉션 정렬(`Comparable`, `Comparator`)과 불변 컬렉션](./10-sorting-and-utils.md)

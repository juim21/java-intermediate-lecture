# 5강. 예외 처리(Exception) 완전 정복

> **한 줄 요약**: 네트워크가 끊기거나 잔액이 부족할 때 `if (result == "FAIL")` 대신 **예외(`Exception`)**를 던지면 정상 흐름과 에러 처리 흐름이 깔끔하게 분리됩니다! 실무에서는 **`RuntimeException`(언체크 예외)**과 **`try-with-resources`**가 핵심입니다.

---

## 1. 자바 예외 계층 한눈에 보기

```mermaid
flowchart TD
    T["Throwable"] --> ERR["Error<br/>(메모리 부족 등 — 잡아서 복구 불가!)"]
    T --> EX["Exception<br/>(체크 예외: 컴파일러가 처리 강제!)"]
    EX --> IO["IOException, SQLException ..."]
    EX --> RE["RuntimeException ⭐<br/>(언체크 예외: 컴파일러가 강제 안 함!)"]
    RE --> NPE["NullPointerException, IllegalArgumentException ..."]
```

| 구분 | 체크 예외 (`Exception` 상속) | 언체크/런타임 예외 (`RuntimeException` 상속) ⭐ |
| :--- | :--- | :--- |
| **컴파일러 검사** | `try-catch`로 잡거나 `throws`로 던지지 않으면 **컴파일 에러!** | 잡지 않아도 컴파일 통과 (자동으로 호출자에게 전파!) |
| **실무 활용** | 실무에서는 거의 직접 만들지 않음 | **⭐ 실무 커스텀 예외 99% 표준!** (스프링 `@Transactional` 자동 롤백!) |

---

## 2. 리소스 자동 정리의 끝판왕: `try-with-resources`

파일, DB 커넥션, 네트워크 소켓을 열었다가 중간에 예외가 터져도 **반드시 `close()`를 호출**해야 합니다!
`AutoCloseable`을 구현한 객체를 `try (...)` 괄호 안에 넣으면 **`finally`를 안 적어도 자바가 알아서 `close()`를 호출**해 줍니다!

---

## 🧪 직접 따라 치는 실습: 커스텀 `RuntimeException` & `try-with-resources`

> 📁 파일 위치: `mid05/ExceptionMain.java`

```java
package mid05;

public class ExceptionMain {

    // ✅ 실무 표준: RuntimeException을 상속한 커스텀 비즈니스 예외!
    static class NetworkSendException extends RuntimeException {
        private final String errorCode;

        public NetworkSendException(String errorCode, String message) {
            super(message);
            this.errorCode = errorCode;
        }
        public String getErrorCode() { return errorCode; }
    }

    // AutoCloseable 구현 -> try (...) 종료 시 close() 자동 실행!
    static class NetworkClient implements AutoCloseable {
        public void connect() { System.out.println("1. 결제 서버 연결 성공"); }

        public void send(String data) {
            if (data.contains("error")) {
                throw new NetworkSendException("NET_500", "결제 서버 전송 실패!");
            }
            System.out.println("2. 전송 완료: " + data);
        }

        @Override
        public void close() {
            System.out.println("3. [자동 호출] 결제 서버 연결 안전 종료!");
        }
    }

    public static void main(String[] args) {
        // ✅ try-with-resources: 예외가 터져도 catch 실행 '직전'에 close()가 자동 호출됨!
        try (NetworkClient client = new NetworkClient()) {
            client.connect();
            client.send("error-payload");
        } catch (NetworkSendException e) {
            System.out.println("4. 예외 처리 -> 코드=" + e.getErrorCode() + ", 메시지=" + e.getMessage());
        }
    }
}
```
```text
1. 결제 서버 연결 성공
3. [자동 호출] 결제 서버 연결 안전 종료!
4. 예외 처리 -> 코드=NET_500, 메시지=결제 서버 전송 실패!
```

---

## 🔥 3. 심화 (Deep Dive): 실무에서 왜 '체크 예외' 대신 '언체크 예외(`RuntimeException`)'를 기본으로 쓸까?

- **체크 예외의 비극 (`throws` 폭탄!)**:
  - DB(`SQLException`)나 네트워크(`ConnectException`) 장애는 사실 서비스나 컨트롤러가 `catch`해도 **복구할 방법이 없습니다!** (DB가 꺼졌는데 코드로 DB를 켤 순 없죠!)
  - 그런데 체크 예외로 두면 `Repository → Service → Controller`까지 **모든 메서드 옆에 `throws SQLException, ConnectException`이 줄줄이 붙어** 코드가 특정 기술에 강하게 오염(DIP 위반!)됩니다.
- **실무 해결책**:
  - 어차피 복구 못 하는 예외는 **언체크 예외(`RuntimeException`)**로 던져서 중간 계층을 깨끗하게 통과시키고,
  - 맨 바깥 **공통 예외 처리기(스프링의 `@RestControllerAdvice`) 한곳에서 일괄 로그 남기고 400/500 JSON 응답**을 내려주는 것이 현대 백엔드의 표준입니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 예외는 크게 **체크 예외(`Exception`)**와 **언체크 예외(`RuntimeException`)**로 나뉜다.
2. 실무에서는 `throws` 오염을 막고 스프링 트랜잭션 자동 롤백을 받기 위해 **언체크 예외(`RuntimeException`)를 기본으로 사용**한다.
3. 외부 자원(파일·DB·네트워크)은 **`try-with-resources` (`AutoCloseable`)**로 안전하게 자동 `close()`한다.

### 퀴즈
1. **Q1**: `try-with-resources` 구문에서 예외가 발생했을 때, `close()`와 `catch` 블록 중 어느 것이 먼저 실행되는가?
2. **Q2**: 자바에서 개발자가 `try-catch`로 잡아서 복구하려 하면 안 되는 최상위 시스템 오류 클래스(`OutOfMemoryError` 등의 부모)는?

<details>
<summary>정답 및 해설 보기</summary>

1. **`close()`가 `catch` 블록보다 먼저 자동 호출**되어 자원을 안전하게 반납한 뒤 `catch`로 넘어갑니다!
2. **`Error`** (`java.lang.Error`)입니다.

</details>

---
👉 다음 강의: [6강. 제네릭 (Generic)](./06-generics.md)

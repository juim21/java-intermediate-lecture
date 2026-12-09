# 6강. 제네릭 (Generic)

> **한 줄 요약**: 모든 걸 담으려고 `Object`를 쓰면 꺼낼 때마다 위험한 형변환(`(String)`)을 해야 하고, 타입마다 클래스를 따로 만들면 코드가 중복됩니다. **제네릭(`<T>`)은 "사용하는 시점에 타입을 딱 지정해 코드 재사용성과 타입 안전성(컴파일 에러 체크)을 둘 다 잡는 기술"**입니다!

---

## 1. 제네릭이 왜 필요할까? (Before vs After)

### ❌ 제네릭 없을 때 (`Object` 상자의 위험)
```java
ObjectBox box = new ObjectBox();
box.set("아메리카노");              // String을 넣었는데...
Integer num = (Integer) box.get(); // 컴파일 통과 -> 실행 시 💥 ClassCastException 폭발!
```

### ✅ 제네릭 `<T>` 도입 (`GenericBox<T>`)
**`<T>`**는 **"Type 자리표시자(빈칸)"**입니다! 상자를 만드는 순간 빈칸 `T`에 원하는 타입(`String`, `Integer`, `Menu`)을 끼워 넣습니다!

```java
public class GenericBox<T> { // T는 아직 미정! 생성 시점에 결정됨!
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; }
}
```
```java
GenericBox<Integer> intBox = new GenericBox<>();
intBox.set(100);
// intBox.set("문자"); // ❌ 즉시 컴파일 에러! 잘못된 타입을 원천 차단!
Integer num = intBox.get(); // ✅ 형변환(캐스팅) 없이 바로 Integer로 꺼냄!
```

---

## 2. 타입 매개변수 제한 (`<T extends ...>`) & 와일드카드 (`?`)

### 2-1. 타입 제한: "아무거나 말고 `Animal` 자식만 들어와!"
```java
// ✅ T는 무조건 Animal 또는 그 자식(Dog, Cat)만 허용!
public class AnimalHospital<T extends Animal> {
    private T animal;
    public void set(T animal) { this.animal = animal; }

    public void checkup() {
        // Animal의 자식임이 보장되므로 Animal의 메서드를 바로 호출 가능!
        System.out.println("진료 동물: " + animal.getName());
        animal.sound();
    }
}
```

### 2-2. 와일드카드 `?` — "어떤 제네릭 상자든 다 받아서 출력만 할게!"
- `GenericBox<Dog>`는 `GenericBox<Animal>`의 자식이 아닙니다! (제네릭은 불공변!)
- 그래서 모든 동물 상자를 공통으로 받으려면 **`GenericBox<? extends Animal>`** (상한 와일드카드)를 씁니다!
  - `?` (비제한): `GenericBox<?>` — 모든 타입 상자 허용
  - `? extends Animal` (상한): `Animal`과 그 **자식** 상자 허용 (**꺼내기(Read) 전용!**)
  - `? super Dog` (하한): `Dog`와 그 **부모** 상자 허용 (**넣기(Write) 전용!**)

---

## 🧪 직접 따라 치는 실습: 타입 안전한 `GenericBox` & `AnimalHospital`

> 📁 파일 위치: `mid06/GenericMain.java`

```java
package mid06;

public class GenericMain {

    static class Animal {
        private final String name;
        public Animal(String name) { this.name = name; }
        public String getName() { return name; }
        public void sound() { System.out.println("동물 소리"); }
    }

    static class Dog extends Animal {
        public Dog(String name) { super(name); }
        @Override public void sound() { System.out.println("멍멍! 🐶"); }
    }

    static class Cat extends Animal {
        public Cat(String name) { super(name); }
        @Override public void sound() { System.out.println("야옹! 🐱"); }
    }

    // ✅ Animal과 그 자식만 받는 제네릭 병원!
    static class AnimalHospital<T extends Animal> {
        private T animal;
        public void set(T animal) { this.animal = animal; }
        public T get() { return animal; }
        public void checkup() {
            System.out.print("[" + animal.getName() + "] 검진 -> ");
            animal.sound();
        }
    }

    // ✅ 와일드카드로 어떤 동물 병원이든 공통 출력!
    static void printHospital(AnimalHospital<? extends Animal> hospital) {
        System.out.println("현재 입원 중: " + hospital.get().getName());
    }

    public static void main(String[] args) {
        AnimalHospital<Dog> dogHospital = new AnimalHospital<>();
        dogHospital.set(new Dog("초코"));
        dogHospital.checkup();

        AnimalHospital<Cat> catHospital = new AnimalHospital<>();
        catHospital.set(new Cat("나비"));
        catHospital.checkup();

        // AnimalHospital<String> strHospital = new AnimalHospital<>(); // ❌ 컴파일 에러! Animal 아님!
        printHospital(dogHospital);
        printHospital(catHospital);
    }
}
```
```text
[초코] 검진 -> 멍멍! 🐶
[나비] 검진 -> 야옹! 🐱
현재 입원 중: 초코
현재 입원 중: 나비
```

---

## 🔥 3. 심화 (Deep Dive): 타입 이레이저(Type Erasure) & PECS 원칙

### 3-1. 컴파일이 끝나면 `<T>`는 사라진다! (타입 이레이저)
- 자바 제네릭은 Java 5에서 하위 호환성을 지키며 추가되었기 때문에, **컴파일 시점에만 타입을 깐깐하게 검사하고 바이트코드(`.class`)에서는 `<T>`를 지워 `Object`(또는 상한 `Animal`)로 바꿔 버립니다!**
- 이 때문에 런타임에 `T`가 무엇인지 알 수 없어서 **`new T()`나 `x instanceof T`는 컴파일 에러**가 납니다!

### 3-2. 와일드카드 암기 공식: **PECS** (Producer-Extends, Consumer-Super)
- 컬렉션에서 값을 **꺼내서 읽기(Producer)**만 할 때 → **`? extends T`** (예: `List<? extends Animal>`)
- 컬렉션에 값을 **집어넣기(Consumer)**만 할 때 → **`? super T`** (예: `List<? super Dog>`)

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 제네릭(`<T>`)은 **컴파일 타임 타입 안전성**과 **코드 재사용성**을 동시에 달성한다.
2. `<T extends Animal>`로 허용할 타입의 상한을 제한하면 내부에서 `Animal` 메서드를 바로 호출할 수 있다.
3. 자바 제네릭은 **타입 이레이저**로 동작하므로 런타임에 `new T()`나 `instanceof T`는 불가능하다.

### 퀴즈
1. **Q1**: `List<Dog>` 변수를 `List<Animal>` 매개변수에 그대로 넘길 수 있을까?
2. **Q2**: 제네릭 클래스 안에서 `T obj = new T();`가 컴파일 에러 나는 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. **아니요!** 제네릭은 불공변이므로 넘길 수 없습니다. 받으려면 `List<? extends Animal>`처럼 상한 와일드카드를 써야 합니다.
2. **타입 이레이저** 때문에 런타임에는 `T`가 `Object`로 바뀌어 실제 어떤 클래스의 생성자를 호출해야 할지 알 수 없기 때문입니다.

</details>

---
👉 다음 강의: [7강. 컬렉션 프레임워크 입문과 `List` (`ArrayList` vs `LinkedList`)](./07-collection-list.md)

## 진행 상황

2가지 간단한 주제를 정해서 페어프로그래밍을 2명씩 짝지어서 진행함. (react tick-tac-toe, simple todo list)

15분마다 각각 상황을 바꿔가며 페어프로그래밍을 진행함.

문제 1. typescript의 기초가 부족한 상태에서 혹은 oop적 관점이 부족한 상태에서 바로 토이 프로젝트를 진행하니 습득력이 떨어지게됨

방안 1. typescript의 문서를 정독하여 서로 내용을 공유해서 각자가 알맞은 학습을 했는지 확인할 수 있게하는 방향으로 진행.

## 1일 차 학습 상황 (2019/11/5)

### Type alias

```
// 정의
type [name] = [interface | primitive type(string, number ...) | Array<T> | ...]
```
alias(별칭)의 역할로 사용할 수 있음.

그렇기때문에 type의 [name]은 interface의 이름과 달리 타입으로서 존재하지않음.

c계열의 typedef 키워드를 생각하면 편하다.

Interface와 달리 primitive type들을 바로 사용할 수 있음.


### Interface

```
// 정의
interface {
  [property-name] : [property-type-name];
  ...
}
```
interface는 property이름과 해당 type을 기술해서 사용할 수 있다.

예를들어 다음처럼 사용한다.

```
interface BigInt {
  // 속성이름 : 타입명;
  container: Array<number>;
}
```

속성을 optional하게 만들 수 있다.

```
interface Foo {
  a?: number;
  b: number;
}
```

interface를 사용할때는 type과의 차이점을 염두해두고 구분해서 사용해야한다.

또한 interface를 사용할때는 최대한 작게 유지하는게 좋다(보통 이를 atomic하다고 한다).

### Generic

다양한 타입을 지원하는 타입을 만들기위해서 사용한다.

```
interface Temp<T> {
  a: T;
}
```

기본적으로 Array 타입이 Generic하다.

```
Array<number>
```

---

## 2일 차 학습 상황 (2019/11/6)

20분 정도 남는 시간에 학습하기로 함.

### Function Declaration

```
// function ({ a, b }: type = { a: default_a, b: default_b })
// function declaration
type apple = {
  a: number;
  b: number;
}
function test({ a = 0, b = 1 }: apple = {a: 1, b: 2}) {
  console.log('apple', a, b);
}

// 결과: 'apple' 1 2
test()
```

인터페이스에서 함수 타입 선언은 다음 예시처럼 할 수 있다.

```
type Callback = (src: number) => void

interface IEngine {
  energy(callback: Callback): number
}

class AppleIEngin implements IEngine {
  constructor() {
    console.log('apple engine create');
  }

  // 이름도 인터페이스에서 선언된것과 같아야한다.
  energy(cb: Callback) {
    cb(10);
    return 10;
  }
}

const apple = new AppleIEngin();
// 결과 : 10
const ret = apple.energy((num) => { console.log(num) });
// 결과 : 10
console.log(ret);
```

### Indexable Type

Indexable Type은 특정 배열의 원소 타입 혹은 특정 객체 속성의 타입을 지원하는 기능이다.

a[1]또는 b['apple']에 타입을 지정하고 싶을때 [propType: number]: any 혹은 [propType: string]: any처럼 지정할 수 있다.

```
interface SquareConfig {
  color?: string;
  width?: number;
  // a['stringIndex'] = 'any type!'
  [hello: string]: any;
}

function createSquare(config: SquareConfig) {
  console.log('square', config.color, config.width, config.hoho, config.hello, config.colour);
}

// 결과: 'square' undefined 100 123 undefined 'red'
createSquare({ colour: "red", width: 100, hoho: 123 });
```

Indexable Type의 index signature는 []안에 있는 내용을 이야기한다.

지원하는 index signature는 number와 string 둘만 지원되고(배열과 객체)

number index signature의 결과타입은 string index signature의 결과타입의 서브 타입이어야한다.

예를 들면 다음과 같다.

```
class Animal {
// ...
}
class Cat extends Animal {
// ...
}

interface Foo {
  [index: number]: Animal;
  // 오류! Animal type은 Cat type의 subtype이 아니다.
  [index: string]: Cat;
}
```

number index signature는 javascript에서 object로 접근하기전에 string으로 변경해서 사용하기때문에 

string index signature의 타입은 number index signature의 타입을 담을 수 있는 부모 타입 혹은 같은 타입이어야한다.

### Interface ? operator

속성에 ? operator를 사용하게 되면 type정의에 undefined를 추가하는 결과를 얻게된다.

```
// (property) SquareConfig.color?: number | undefined

interface SquareConfig {
  color?: number;
}
```

### type assertion

```
variable as assertedType
```

variable이 assertedType이라는 타입이라고 강제로 지정하는 기능이다.

하지만, 실제 c, c++에서의 타입 캐스팅처럼은 동작하지않으므로 유의해서 사용해야한다.

### undefined, null, void

undefined와 null값은 각자의 이름으로된 타입을 지닌다.

void는 반환값이 없음을 표현하고 싶을때 사용하는 타입이다.

---

## 3일 차 학습 상황 (2019/11/7)

오전 시간을 활용해 학습

### Indexable Types

- Indexable types는 인덱스의 타입을 묘사하는 index signature를 갖는다.
- Index signature는 `string`과 `number` 두 타입이 있다.

```ts
class Animal {
    name: string;
}
class Dog extends Animal {
    breed: string;
}

// Error: indexing with a numeric string might get you a completely separate type of Animal!
interface NotOkay {
    [x: number]: Animal;
    [x: string]: Dog;
}
```

**Index signature의 `number` 타입으로 반환된 타입은 `string` 타입으로 반환된 타입의 서브타입이어야만 한다.**  
(자바스크립트는 object에 대해 인덱스하기 전 문자열로 변환하므로 `100` 인덱스는 `"100"` 인덱스와 같다.)

number 타입으로 반환된 타입 Animal이 string 타입으로 반환된 타입 Dog의 서브타입이 아니므로 에러가 발생한다.

![IS-A](https://user-images.githubusercontent.com/46277703/68385498-41950580-019d-11ea-8841-c90eaa82a9cb.JPG)
> (Dog가 Animal의 서브타입이다.)

### Interface Extending Classes

- `interface`가 `class`를 상속할 때, 클래스의 member들(`private`, `protected` 포함)을 상속하지만 implementation은 상속하지 않는다. (implementation을 제공하지 않는 클래스를 선언한다.))

- **`private` 혹은 `protected` member를 가진 클래스를 상속하는 `interface`를 implement 하려면 그 클래스 혹은 서브클래스로 구현해야한다.**

```ts
class Control {
    private state: any;
}

interface SelectableControl extends Control {
    select(): void;
}

class Button extends Control implements SelectableControl {
    select() { }
}

class TextBox extends Control {
    select() { }
}

// Error: Property 'state' is missing in type 'Image'.
class Image implements SelectableControl {
    private state: any;
    select() { }
}

class Location {

}
```

SelectableControl interface는 Control 클래스의 state를 포함한다.  
state가 `private` member이므로 SelectableControl을 implement하려면 Control 클래스 혹은 서브클래스여야한다.

- Image 는 SelectableControl을 implement하지만 Control (서브)클래스가 아니므로 에러가 발생한다.  
(SelectableControl를 통해 Control 내 `private` member인 `state`에 접근할 수 있다.)
- Button, TextBox는 SelectableControl의 서브타입이지만 Image와 Location은 아니다.

### Structual SubTyping
```js
interface Named {
    name: string;
}

class Person {
    name: string;
}

let p: Named;
// OK, because of structural typing
p = new Person();
```

위의 코드를 보면 Named 인터페이스로 타입을 지정하고 Person 클래스의 인스턴스를 넣었다. java나 C#은 이럴 경우 에러를 낸다. (저런 언어들을 nominally-typed languages이라고 한다.)

위 코드를 실행해도 에러가 나지 않는 이유는 Named의 멤버 타입과 person의 멤버 타입이 같기 때문이다.

### Type Compatibility
```js
let x = (a: number) => 0;
let y = (b: number, s: string) => 0;

y = x; // OK
x = y; // Error
```
위의 예제를 structual subtyping을 적용해 보면 이해하기 쉽다. 각각의 가진 파라미터 타입들이 달라서 위와 같은 경우가 나온다.
그렇다면 왜 타입스크립트는 이와 같은 시스템을 채택한 걸까? 공식 문서에서는 다음과 같이 나와 있다.

```js
let items = [1, 2, 3];

// Don't force these extra parameters
items.forEach((item, index, array) => console.log(item));

// Should be OK!
items.forEach(item => console.log(item));
```
사용하지 않는 파라미터들은 추가하지 말라는 것처럼 불필요한(타입이 맞지 않으면) 경우를 막으려고 하기 때문이다.
## 진행 상황

2가지 간단한 주제를 정해서 페어프로그래밍을 2명씩 짝지어서 진행함. (react tick-tac-toe, simple todo list)

15분마다 각각 상황을 바꿔가며 페어프로그래밍을 진행함.

문제 1. typescript의 기초가 부족한 상태에서 혹은 oop적 관점이 부족한 상태에서 바로 토이 프로젝트를 진행하니 습득력이 떨어지게됨

방안 1. typescript의 문서를 정독하여 서로 내용을 공유해서 각자가 알맞은 학습을 했는지 확인할 수 있게하는 방향으로 진행.

## 1일차 학습 상황 (2019/11/5)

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
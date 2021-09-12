#### RefDom

```
DOM 은 사실 브라우저가 이해하는 페이지 구조

(소근소근)
왜 이걸 Dom 조작하기 라고 할까?
사실은 element 조작하기가 아닐까?..

+ Why React?

document.getElementById 류를 사용하지 않고, useRef 라는 별도의 방법을 제공할까?

리액트가 최적의 상황을 스스로 관리하는 틀 안에서 무엇인가 도달하고 관리하기 위해서 RefDom 을 사용합니다. 엘리멘트만 도달하는 것은 아니다, 값으로 독립적으로 사용하고 싶은 공간으로 사용할 수 있다 -> 조금 더 찾아볼 필요는 있으나 개발에서는 getElement ID로 파악하고 진행을 일단 할 것 같습니다.

current

Form 다루기
// 기존에 이뤄지는 이벤트를 막기 위해서 사용
onSubmit => event.preventDefault();
// 홈 태그 안에 있는 값을 꺼낼 때, dir < 를 사용해서 element 구조를 파악할 수 있다.
event.target.elements => console.dir(element)

validation => onChange
controlled => input 의 value 를 직접 관리 

Error 다루기
Error Boundary => Catch Error 해서 보여주기
Fallback => Error 가 났을 때, 보여줄 컴포넌트

* error 같은 경우는 함수형 컴포넌트가 아닌 클래스형 컴포넌트로 만들었다.
```
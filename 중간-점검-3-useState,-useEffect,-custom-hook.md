#### 컴포넌트? 앨리먼트 ? DOM?

```
주의 
'컴포넌트' 와 '엘리먼트' 를 혼동할 수 있습니다.

엘리먼트는 컴포넌트의 '구성 요소'

DOM : 논리 트리
컴포넌트 : 앨리먼트의 집합 👍 
앨리먼트 : 요소
```

#### 컴포넌트 사이드 이펙트 다루기
```
사이드 이펙트 = 부작용
의도하지 않은 효과 VS 부수 효과

window.localStorage 를 사용한다면, 윈도우에 있는 로컬스토리지를 읽어야 한다. 그렇다면 IO 읽고 쓰는 것에서 딜레이가 있을 수 있다.
그리고, console.log("render"); 를 적어 놓고 테스트를 진행했을 때, 검색창에 글을 입력할 때마다 값이 들어감. 위쪽 내용이 변화무상 하다면, 처음 호출 되고 
이 값이 어디를 들렸다 와야하기 때문에 바로 읽어서 사용을 못할 수도 있기 때문에 (글거나 클 때 리소스가 많이 소모 됨) 그럴 때 함수로 값을 넣어줄 수 있는 useEffect 를 이용한다. 

무슨 말이냐? 맨 처음 조금 늦게 읽더라도 딜레이가 있더라도 값을 가져올 수 있다.

정리 해보자.

검색창에 내가 검색을 할 것이고, 그 검색 창안에 값이 변화할 때마다 localStorage 를 들렸다가 와야하는데.. 클릭 했을 때나 다른 이벤트 까지 일어났을 때 들렸다 오는 것은 굉장히 비효율적입니다. 그래서, useEffect 에 두번째 인자를 이용하여, [keyword] // keyword 가 변화할 때만 window.localStorage 함수를 호출 할 수 있다.

useState => lazy initialize (지연된 초기화)
== 초기 값을 가져올 때 시간이 걸리거나, 리소스가 많이 필요하다면, 초기 값 가져오는 것을 함수에 넣을 수 있다. 그것을 lazy initialize 라고 한다.
useEffect => dependency array
```

#### 커스텀 훅 만들기

```
클린코드 규칙

1. 찍어내기/반복  => 함수화
2. useState / useEffect 함수 반복 => 우리의 '커스텀 훅' 을 만든다
```
##### 커스텀 훅 코드
```
<!DOCTYPE html>
<html lang="en">
  <body>
    <div id="root"></div>
    <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script type="text/babel">
      const rootElement = document.getElementById("root");

      // 커스텀 훅 제작 - useState, useEffect 반복사용 제거를 위함 
      const useLocalStorage = (itemName, initValue = "") => {
        const [state, setState] = React.useState(() => {
          return window.localStorage.getItem(itemName) || initValue;
        });
        React.useEffect(() => {
          window.localStorage.setItem(itemName, state);
        }, [state]);

        return [state, setState];
      };
      // App 컴포넌트
      const App = () => {
        const [keyword, setKeyword] = useLocalStorage("keyword");
        const [result, setResult] = useLocalStorage("result");
        // localStorage 에 함수 호출 시, string 으로 값을 받고 있는데, typing 같은 경우, boolean 값이 므로 두 번째 인자를 받음.
        const [typing, setTyping] = useLocalStorage("typing", false);

        const handleChange = (event) => {
          setKeyword(event.target.value);
          setTyping(true);
        };
        const handleClick = () => {
          setTyping(false);
          setResult(`you found this ${keyword}`);
        };

        return (
          <>
            <input onChange={handleChange} value={keyword} />
            <button onClick={handleClick}> search </button>
            <p> {typing ? `I will find this ${keyword}!!!`: result}</p>
          </>
        );
      };

      ReactDOM.render(<App />, rootElement);
    </script>
  </body>
</html>
```

#### HOOK FLOW

```
1. App-Child
컴포넌트를 그리고 훅을 이용했는데, 그 훅이 언제 부르고 사라지고 중첩적으로 컴포넌트를 그렸을 때 컴포넌트 간에 훅의 호출 타이밍을 보자는 것을 목적

* 정리
 - useState 으로 정의를 내렸을 때, 이전 값을 가지고 있기 때문에 prev 를 활용하여 boolean 일 경우 (prev) => !prev 를 활요하여, true / false 를 무제한으로 바꿀 수 있다.
 - useEffect 는 render 이 끝난 후에 발생한다. 이유는 사이드 이펙트니까~ 부수 효과 이기 때문에...^^!

2. Clean up

* 정리
 - useEffect 사용 시 clean up 함수 호출 되고, useEffect 가 실행된다.
    
clean-up 함수 설정 => mount 가 되었을 때는 호출 되지 않지만, 한 번이라도 설정이 되어 있으면 cleanup을 시켜주고 useEffect를 호출 하는 식으로 된다.
즉, useEffect 안에 localStorage.setItem 을 사용한 경우 clean up 함수에서 초기화를 시켜준다 아래 코드를 보자.

 useEffect() => {
    window.localStorage.setItem("변수", "들어갈 값");
    // clean - up 함수
    return () => {
        localStorage.clear();
    }
 } 
```

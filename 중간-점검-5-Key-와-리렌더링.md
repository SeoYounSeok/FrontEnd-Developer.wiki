#### Key 와 리렌더링

##### Key 와 리렌더링 1차 코드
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
      const todos = [
        { id : 1, value : "test1"},
        { id : 2, value : "test2"}
      ]


      const App = () => {
        const [items, setItems] = React.useState(todos);

        const handleDoneClick = (todo) => {
          // MDN filter() https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/filter
          setItems((itmes) => items.filter((item) => item !== todo));
        }
        const handleRestoreClick = () => {
          setItmes((itmes)=> [
            ...items,
            todos.find((item) => !items.includes(item))
          ])
        }
        return (
          <>
            {items.map((todo)=>(
              <div>
                <span>{todo.value}</span>
                <button onClick = {() => handleDoneClick(todo)}>Done</button>
              </div>
            ))}
            <button onClick={()=> {handleRestoreClick}}>Restore</button>
          </>
        )
      }
      console.log("App render End");
      ReactDOM.render(<App />, rootElement);
    </script>
  </body>
</html>
```

##### Key 와 리렌더링 2차 코드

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
      const todos = [[
        { id : 1, value : "test1"},
        { id : 2, value : "test2"},
        { id : 3, value : "test3"}
      ],
      [
        { id : 2, value : "test2"},
        { id : 1, value : "test1"},
        { id : 2, value : "test2"}
      ],
      [
        { id : 3, value : "test3"},
        { id : 2, value : "test2"},
        { id : 1, value : "test1"}
      ]
    ]


      const App = () => {
        const [items, setItems] = React.useState(todos);

        React.useEffect(() => {
          const interval = setInterval(()=>{
            const ramdom = Math.floor(Math.random * 2);
            setItems(todos[ramdom]);
          },1000)
          return () => {
            clearInterval(interval);
          }
        },[])

        const handleDoneClick = (todo) => {
          // MDN filter() https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/filter
          setItems((itmes) => items.filter((item) => item !== todo));
        }
        const handleRestoreClick = () => {
          setItmes((itmes)=> [
            ...items,
            todos.find((item) => !items.includes(item))
          ])
        }
        return (
          <>
            {items.map((todo)=>(
              <div key= {todo.id}>
                <span>{todo.value}</span>
                <button onClick = {() => handleDoneClick(todo)}>Done</button>
              </div>
            ))}
            <button onClick={()=> {handleRestoreClick}}>Restore</button>
          </>
        )
      }
      console.log("App render End");
      ReactDOM.render(<App />, rootElement);
    </script>
  </body>
</html>
```
##### 조금 더 알아보자.
```
Keys 속성은 지정하는 것은 어렵지 않지만 유일한 값으로 설정하여 재 사용할 수 있게 해주어야 한다.

가끔 예제를 보면, key = {index} 이런식으로 되어있는 것을 가끔 볼 수 있다. 하지만, 공식 문서에서는 최후의 수단으로 말하고 있다! 유일 값이 아니기 때문 (재배열시)..

무튼, 인덱스를 key로 사용하면, 항목의 순서가 바뀌었을 때 key 값도 계속 바뀔 것이다. 그 결과로, state가 엉망이 되거나 의도하지 않은 방식으로 바뀔 수도 있다. (비효율적)
```

#### 상태 끌어올리기

```
예) ID , PASSWORD / BUTTON 로그인 구축, // ID 와 PASSWORD 모두 입력이 되어 있을 때만 BUTTON ENABLED 되도록 한다.
```

#### Data Fetch API
```
Fetch API

서버 로 부터 데이터를 가져와서 프론트에 뿌려주는 형식으로 진행한다.
API  의 방식은 여러가지 이므로 확인해보고 사용을 추천한다. fetch / axois  등등
```
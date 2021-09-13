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
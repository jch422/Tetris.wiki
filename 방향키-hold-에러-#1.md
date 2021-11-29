### 진행상태
`useRequestAnimationFrame.js` 에서는  
requestAnimationFrame을 사용하여, 전달된 delay 마다 callback 함수를 수행하는 useAnimationFrame hook을 작성하였다.
```js
const useAnimationFrame = (callback, _delay, playing) => {
  const [delay, setDelay] = useState(_delay);
  const timeRef = useRef(0);
  const counterRef = useRef(0);
  const savedCallbackRef = useRef();
  const requestIdRef = useRef();

  useEffect(() => {
    savedCallbackRef.current = callback;
  }, [callback]);

  useEffect(() => {
    if (!playing) {
      return;
    }
    const update = (time = 0) => {
      const timeDiff = time - timeRef.current;
      counterRef.current += timeDiff;
      timeRef.current = time;

      if (counterRef.current > delay) {
        savedCallbackRef.current();
        counterRef.current = 0;
      }
      requestIdRef.current = requestAnimationFrame(update);
    };

    requestIdRef.current = requestAnimationFrame(update);

    return () => cancelAnimationFrame(requestIdRef.current);
  }, [delay, playing]);

  return [delay, setDelay, requestIdRef];
};
```
`Tetris.js` 에서는 게임 진행중 여부를 나타내는 `playing` 을 state로 관리하고 있고, 
블록을 아래로 한 칸 떨어뜨리는 `drop 함수`, 그리고 몇 ms를 주기로 drop을 실행할지 결정하는 `delay`를 useAnimationFrame hook의 인자로 넘겨주고 있다.
따라서 1초마다 테트리스 블록(tetromino)이 y축으로 1칸씩 떨어지는 기능을 구현한 상태이다.
`DROP_SLOW=1000`
```js
const drop = () => {
    if (checkCollision(arena, player, DOWNWARD)) {
      setPlayer((prev) => ({ ...prev, collided: true }));
      return;
    }
    movePlayer(DOWNWARD);
  };

const [dropDelay, setDropDelay, requestIdRef] = useAnimationFrame(drop, DROP_SLOW, playing);
```

### 문제점  
블록이 1초마다 한 칸씩만 아래로 이동하면 너무 느리기 때문에 보통 :arrow_down:키를 연속적으로 누르거나, 꾹 누른상태를 유지한다면
테트리스 블록이 더 빠르게 떨어진다. onKeyDown 이벤트로 :arrow_down:키가 입력되었다면 drop 함수가 실행되도록 설정했다.
:arrow_down:키를 연타했을 때는 drop이 정상적으로 실행되었지만, 꾹 누르고 있었을 때는 예상과 다르게 작동했다.

<img src="https://user-images.githubusercontent.com/38288479/143775660-7e2ce6aa-a5a7-4d2d-a43f-be8cc2b048f6.png" width="300" />  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://user-images.githubusercontent.com/38288479/143775677-542c4b84-f0a9-4adc-98d2-4edc8ee971e8.png" width="300" />  

:arrow_down:키를 꾹 누르고 있는 동안, 테트리스 블록이 한 칸씩 떨어지면서 순차적으로 화면에 렌더링 되는 대신, 키가 눌린 횟수 만큼 이동한 화면만 최종적으로 렌더링 되었다.
추측컨대, 누르고 있는 동안 계속해서 setState 가 실행되면서 화면에 온전하게 그려지기 이전에 또 새로운 화면 update를 일으킨 것 같다.
예를들어 화면을 업데이트하기 위해 0.5초의 시간이 필요하다고 가정할 때, 테트리스 블록을 1칸 떨어뜨리는 drop 함수가 0.1초 간격으로 5회 호출되면 원래 위치에서
5칸 아래로 이동한 테트리스 블록이 화면에 렌더된 것이다.

### 해결방법
문제의 원인은 짧은 시간 동안 너무 빈번하게 drop이 호출되면서 화면이 그려지기 이전에 새로 update를 발생시켰기 때문이라고 생각했다.  
사용자의 :arrow_down:키 입력때 마다 drop을 호출하는 방식에서, 처음 :arrow_down:키가 눌렸을 때 delay를 0.07로 줄이는 방식으로 변경했다.  
(느린 낙하 속도의 delay = 1000ms, 빠른 낙하 속도의 delay = 70ms) 

`기존 코드`
```js
case 'ArrowDown':
        drop();
```
`변경한 코드`
```js
case 'ArrowDown':
        if (dropDelay === DROP_SLOW) {
          setDropDelay(DROP_FAST);
        }
```
useAnimationFrame hook에서 callback 함수(drop)의 실행은 useEffect hook 내부에서 정의한 update 함수에 의해 결정되는데,  
useEffect hook의 의존성 배열에는 delay가 있기 때문에 delay가 변경될 때 마다 update가 호출되는 주기도 변경이되고 따라서 블록의 낙하 속도가 다르게 렌더된다.
결국 처음 :arrow_down:키를 누른 시점에 dropDelay가 짧아지게 되면서 블록이 바로 떨어지는 것 처럼 구현할 수 있다. 하지만 한 번만 눌렀어도 dropDelay가 짧아진 상태이기 때문에 블록은 계속해서 빠르게 낙하한다. 그래서 추가적으로 onKeyUp 이벤트로 dropDelay를 원래의 느린속도(1000ms)로 초기화하는 설정을 추가했다.

```js
const resetDropDelay = ({ key }) => {
    if (!playing) return;
    if (key !== 'ArrowDown') return;
    setDropDelay(DROP_SLOW);
  };
```
따라서 :arrow_down:를 한 번만 누를 경우에는
`onKeyDown` 때 `setDropDelay(DROP_FAST)`가 실행되어 블록이 한 칸 빠르게 낙하하고  
이어서 키를 때는 순간 `onKeyUp` 이벤트에 설정된 `setDropDelay(DROP_SLOW)` 가 실행되면서  
블록 낙하 주기가 다시 1초(1000ms)로 돌아오게 된다.  
만약 :arrow_down:키를 계속 누르고 있다면 `onKeyUp` 이벤트가 호출되지 않기 때문에 0.07초의 delay로 계속해서 
drop 함수가 호출되면서 블록이 빠르게 낙하하게 된다.





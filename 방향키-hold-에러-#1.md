### 진행상태
requestAnimationFrame을 사용하여, 전달된 delay 마다 callback 함수를 수행하는 useAnimationFrame hook을 작성하였고,
이를 적용하여 1초마다 테트리스 블록(tetromino)가 y축으로 1칸씩 떨어지는 drop 함수를 구현하였다.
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
    if (playing) {
      requestIdRef.current = requestAnimationFrame(update);
    }

    return () => cancelAnimationFrame(requestIdRef.current);
  }, [delay, playing]);

  return [delay, setDelay, requestIdRef];
};
```

### 문제점
블록이 1초마다 한 칸씩만 아래로 이동하면 너무 느리기 때문에 보통 화살표 아래 방향키를 연속적으로 누르거나, 꾹 누른상태를 유지한다면
테트리스 블록이 더 빠르게 떨어져야 한다. onKeyDown 이벤트로 화살표 아래 방향키가 입력되었다면 drop 함수가 실행되도록 설정했다.
↓ 키를 연타했을 때는 정상적으로 실행되었지만, 꾹 누르고 있었을 때는 예상과 다르게 작동했다.

<img src="https://user-images.githubusercontent.com/38288479/143775660-7e2ce6aa-a5a7-4d2d-a43f-be8cc2b048f6.png" width="300" />  :arrow_right: 
<img src="https://user-images.githubusercontent.com/38288479/143775677-542c4b84-f0a9-4adc-98d2-4edc8ee971e8.png" width="300" />  
아래방향 키를 꾹 누르고 있는 동안, 테트리스 블록이 한 칸씩 떨어지면서 순차적으로 화면에 렌더링 되는 대신, 키가 눌린 횟수 만큼 이동한 화면만 최종적으로 렌더링 되었다.
추측컨대, 누르고 있는 동안 계속해서 setState 가 실행되면서 화면에 온전하게 그려지기 이전에 또 새로운 화면 update를 일으킨 것 같다.
예를들어 화면을 업데이트하기 위해 0.5초의 시간이 필요하다고 가정할 때, 테트리스 블록을 1칸 떨어뜨리는 drop 함수가 0.1초 간격으로 5회 호출되면 원래 위치에서
5칸 아래로 이동한 테트리스 블록이 화면에 렌더된 것이다.

### 해결방법
문제의 원인은 짧은 시간 동안 너무 빈번하게 화면 update를 발생시켰기 때문이라고 생각했다.  






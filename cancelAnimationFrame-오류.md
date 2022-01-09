### 문제점
- useAnimationFrame hook은 블록이 1칸씩 낙하되는 기능을 구현하기 위해 만들었는데
- 아주 가끔씩 게임이 종료된 후에도 여전히 requestAnimationFrame을 통해 등록한 update 함수가 종료되지 않고 실행되는 오류가 있었다.
- 게임이 종료되는 시점에는 `started` 값으로 false가 들어와서 이전의 request에 대해 cancelAnimationFrame이 적용되어야 정상일테지만
- 무슨 이유에서인지 requestAnimationFrame은 멈추지 않고 계속해서 update를 재귀적으로 호출했다.

### 문제 원인
- 지속적으로 발생하지 않고 이따금씩 발생해서 아직까지도 정확한 원인을 파악하지 못했다.

### 문제에 대한 대처
- 처음에는 위와 같은 문제의 원인이 cancelAnimationFrame이 필요한 시점에 제대로 호출되지 않은것 때문이라고 생각했다.
- 그래서 두 번째 useEffect hook의 콜백함수의 시작부분에 cancelAnimationFrame을 추가했다.
- 이렇게 하면 clean-up 함수에서 cancelAnimationFrame이 정상적으로 실행되지 않았을지라도 대신해서 멈춰줄 수 있지 않을까 생각했는데
- 결과는 아쉽게도 아무런 소용이 없었다.
- 그다음에 시도한 것은
- `const playingRef = useRef(started);` 라는 ref를 한 개 추가한 것이다.
- 그리고 useEffect hook을 통해 현재 애니메이션 실행 여부를 나타내는 started의 상태를 playingRef에 저장하도록했다. `playingRef.current = started;`
- 마지막으로 update 함수의 첫 줄에서 `if (!playingRef.current) return;`를 통해 게임이 종료되어 추가적인 animationFrame을 요청하지 말아야한다면
- 조기 종료를 하도록 구현하여 `requestAnimationFrame(update)`를 하지못하도록 변경했다.
- 아래는 useAnimationFrame에 대한 수정한 전체 코드이다.
```js
const useAnimationFrame = (callback, delay, started) => {
  const [interval, setInterval] = useState(delay);
  const timeRef = useRef(0);
  const counterRef = useRef(0);
  const savedCallbackRef = useRef();
  const playingRef = useRef(started); // request가 종료되지 않는 버그때문에 update 함수 종료를 위해 추가
  const requestIdRef = useRef();
  const cancelAnimation = useCallback(() => cancelAnimationFrame(requestIdRef.current), []);

  useEffect(() => {
    savedCallbackRef.current = callback;
  }, [callback]);

  useEffect(() => {
    playingRef.current = started;
    if (!started) return;

    const update = (time = 0) => {
      if (!playingRef.current) return;
      const timeDiff = time - timeRef.current;
      counterRef.current += timeDiff;
      timeRef.current = time;

      if (counterRef.current > interval) {
        savedCallbackRef.current();
        counterRef.current = 0;
      }
      requestIdRef.current = requestAnimationFrame(update);
    };

    update();

    return () => cancelAnimationFrame(requestIdRef.current);
  }, [interval, started]);

  return [interval, setInterval, cancelAnimation];
};
```
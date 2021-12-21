아래방향키 -> drop 가속 -> 아래방향키 떼었을 때 drop 속도 정상화
```js
const useAnimationFrame = (callback, _delay, started) => {
  const [delay, setDelay] = useState(_delay);
  const timeRef = useRef(0);
  const counterRef = useRef(0);
  const savedCallbackRef = useRef();
  const requestIdRef = useRef();

  useEffect(() => {
    savedCallbackRef.current = callback;
  }, [callback]);

  useEffect(() => {
    // 가끔씩 clean-up 함수가 정상적으로 cancelAnimationFrame을 못하는 버그가 있음.
    cancelAnimationFrame(requestIdRef.current);
    if (!started) return;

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

    update();

    return () => cancelAnimationFrame(requestIdRef.current);
  }, [delay, started]);

  return [delay, setDelay, cancelAnimation];
};
```
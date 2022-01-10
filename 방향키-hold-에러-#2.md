### 진행상황
- :arrow_down:를 꾹 누르고 있을 때는 interval을 낮춤으로써 drop() 함수 호출 간격을 짧게했다.
- :arrow_left:  OR :arrow_right: 키를 누르고 있을 때는 왼쪽/오른쪽으로 이동시킨 새로운 arena를 리렌더 해야한다.
- 초기 구현은 블록을 왼쪽이나 오른쪽으로 바로 이동시키기 전에 `checkCollision` 호출을 통해 충돌 검사를 했다.
- 만약 블록을 왼쪽 혹은 오른쪽으로 이동시켰을 경우 충돌이 발생한다면 조기 종료를 해야하고, 
- 충돌이 발생하지 않는 경우에만 `movePlayer()`를 호출하도록 했다.
```js
case 'ArrowLeft':
    if (checkCollision(arena, player, LEFTWARD) || player.collided) return;
    return movePlayer(LEFTWARD);
case 'ArrowRight':
    if (checkCollision(arena, player, RIGHTWARD) || player.collided) return;
    return movePlayer(RIGHTWARD);
```
### 문제점
- 하지만 이러한 방식은 [방향키 hold 에러 #1](https://github.com/jch422/Tetris/wiki/%EB%B0%A9%ED%96%A5%ED%82%A4-hold-%EC%97%90%EB%9F%AC-%231)과 같은 오류를 발생시켰다.
  - 블록이동이 부드럽게 한 칸씩 이동하면서 렌더되는게 아니라, 한 번에 3~4칸이 움직인 후의 arena가 렌더되었다.

### 문제원인
- onkeydown 이벤트가 너무 빠르게 호출되면서 화면을 새로 그리기도 전에 새롭게 setState를 요청하는 것이 문제인 것 같다.
- player의 모든 onkeydown 이벤트에 대하여 함수를 호출하게 되면 계산량이 많아지게 되고 블록의 위치를 화면에 동기적으로 나타낼 수 없기 때문에
- :arrow_left:  OR :arrow_right: 키가 눌러진 상태라면 적절한 빈도(화면을 정상적으로 렌더할 수 있는)로 `movePlayer` 함수를 호출하는 방식으로 수정해야했다.

### 수정한 코드
```js
case 'ArrowLeft':
    if (checkCollision(arena, player, LEFTWARD) || player.collided) return;
    return repeat ? handleKeyHold(movePlayer, LEFTWARD) : movePlayer(LEFTWARD);
case 'ArrowRight':
    if (checkCollision(arena, player, RIGHTWARD) || player.collided) return;
    return repeat ? handleKeyHold(movePlayer, RIGHTWARD) : movePlayer(RIGHTWARD);
```
`repeat`은 KeyboardEvent의 속성 중 하나인데, 현재 입력된 키가 연속적 입력, 즉 눌려진 상태인지를 가르쳐준다. repeat인 경우 `handleKeyHold` 함수를 호출하도록 했다.  
`handleKeyHold` 함수는 호출될때마다 cnt수가 1씩 증가하고 `KEYHOLD_MAX_CNT`에 도달하게 되면 callback함수를 실행한다.  
callback 함수는 당연히 movePlayer 함수이다.

```js
const handleKeyHold = useCallback((callback, args) => {
    if (++keyHoldCounterRef.current >= KEYHOLD_MAX_CNT) {
      callback(args);
      keyHoldCounterRef.current = 0;
    }
}, []);
```


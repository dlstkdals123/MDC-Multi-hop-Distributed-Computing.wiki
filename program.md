# program

## MDC

### MDC-동작방식 (수정 예정)
크게 두 가지 방식으로 작동됩니다.  

#### `SubtaskInfo`가 `DNNOutput`보다 먼저 도착한 경우 (추후 그림 추가 예정, 정상경우, 중간에 없는 경우)
1. 먼저 도착한 `SubtaskInfo`을 `VirtualQueue`에 저장합니다.
2. 나중에, 어떠한 `DNNOutput`가 도착합니다.
3. 도착한 `DNNOutput`에 해당하는 `SubtaskInfo`가 있는 지 확인합니다. 
4. 없다면, `DNNOutput`을 `AheadOutputQueue`에 저장합니다.
5. 있다면, `SubtaskInfo`을 통해 `DNNOutput`을 처리합니다.
6. `SubtaskInfo`가 종료라면 결과를 Controller에게 전송합니다.

#### `DNNOutput`가 `SubtaskInfo`보다 먼저 도착한 경우 (추후 그림 추가 예정)
1. 먼저 도착한 `DNNOutput`을 `AheadOutputQueue`에 저장합니다.
2. 나중에 어떠한 `SubtaskInfo`가 도착합니다.
3. 도착한 `SubtaskInfo`에 해당하는 `DNNOutput`가 있는 지 확인합니다.
4. 없다면, `SubtaskInfo`을 `VirtualQueue`에 저장합니다.
5. 있다면, 
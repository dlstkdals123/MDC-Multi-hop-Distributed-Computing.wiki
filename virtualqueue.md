# virtualqueue

가상 큐와 미리 도착한 출력을 관리하는 모듈입니다.  
서브태스크의 실행 대기열과 네트워크 지연으로 인해 먼저 도착한 DNNOutput을 관리합니다.

## VirtualQueue

가상큐를 관리하는 클래스입니다.  
서브태스크 정보와 DNNSubtask를 저장하고, 백로그를 추적하며, 오래된 서브태스크를 가비지 컬렉션합니다.

### Attributes

`subtask_infos`: Dict[SubtaskInfo, Tuple[DNNSubtask, int]]

- 서브태스크 정보와 서브태스크를 저장합니다.
- 키는 SubtaskInfo, 값은 (DNNSubtask, 시작시간) 튜플입니다.

`_last_update_time`: float

- 마지막 업데이트 시간입니다. (ns)
- 백로그 업데이트 시 시간 간격을 계산하는 데 사용됩니다.

`mutex`: threading.Lock

- 스레드 안전성을 위한 뮤텍스입니다.
- 여러 스레드에서 동시에 큐에 접근할 때 데이터 일관성을 보장합니다.

### Method

`garbage_subtask_collector(collect_garbage_job_time=)`: parameter `int`, no return

- 오래된 서브태스크를 제거합니다.
- 매개변수:
  - `collect_garbage_job_time`: 최대 대기 시간 (초)
- 현재 시간과 서브태스크 시작 시간을 비교하여 오래된 항목을 제거합니다.

`update_backlog(computing_capacity=, transfer_capacity=)`: parameter `float, float`, no return

- 백로그를 업데이트합니다.
- 노드의 계산량과 전송량을 시간 간격으로 나누어 각 서브태스크의 백로그를 감소시킵니다.
- 매개변수:
  - `computing_capacity`: 노드의 계산량 (GFLOPs/s)
  - `transfer_capacity`: 노드의 전송량 (KB/s)

`exist_subtask_info(subtask_info=)`: parameter `SubtaskInfo`, return `bool`

- 서브태스크 정보가 존재하는지 확인합니다.
- 매개변수:
  - `subtask_info`: 확인할 서브태스크 정보
- 반환값:
  - 서브태스크 정보 존재 여부

`add_subtask_info(subtask_info=, subtask=)`: parameter `SubtaskInfo, DNNSubtask`, return `bool`

- 서브태스크 정보와 서브태스크를 추가합니다.
- 매개변수:
  - `subtask_info`: 추가할 서브태스크 정보
  - `subtask`: 추가할 서브태스크
- 반환값:
  - 추가 성공 여부 (이미 존재하는 경우 False)

`get_subtask_info(subtask_info_id=)`: parameter `str`, return `SubtaskInfo`

- 서브태스크 정보를 반환합니다.
- 막 도착한 DNNOutput은 잘못된 subtask_info을 가지고 있습니다. 이 객체를 update을 위해 사용합니다.
- 매개변수:
  - `subtask_info_id`: 찾을 서브태스크 정보의 ID
- 반환값:
  - 찾은 서브태스크 정보

`get_subtask(subtask_info=)`: parameter `SubtaskInfo`, return `DNNSubtask`

- 서브태스크를 찾아 반환합니다.
- 매개변수:
  - `subtask_info`: 찾을 서브태스크 정보
- 반환값:
  - 찾은 서브태스크
- 예외:
  - 서브태스크를 찾지 못한 경우 Exception 발생

`del_subtask_info(subtask_info=)`: parameter `SubtaskInfo`, no return

- 서브태스크를 제거합니다.
- 매개변수:
  - `subtask_info`: 제거할 서브태스크 정보

`get_backlogs()`: no parameter, return `Dict[LayerNodePair, float]`

- 대기중인 서브태스크에 대해서 출발지와 도착지에 대한 백로그 총합을 반환합니다.
- 백로그는 서브태스크의 계산량 또는 전송량을 의미합니다.
- 반환값:
  - 대기중인 서브태스크의 백로그 총합 (링크별로 그룹화)

## AheadOutputQueue

미리 도착한 DNNOutput을 저장하는 클래스입니다.  
일반적으로는 SubtaskInfo가 먼저 도착하지만, 네트워크 지연 등으로 인해 DNNOutput이 먼저 도착할 수 있습니다.  
이러한 경우를 대비하여 DNNOutput을 임시로 저장합니다.

### Attributes

`_dnn_outputs`: Dict[SubtaskInfo, Tuple[DNNOutput, int]]

- 미리 도착한 DNNOutput을 저장합니다.
- 키는 SubtaskInfo, 값은 (DNNOutput, 시작시간) 튜플입니다.

`_mutex`: threading.Lock

- 스레드 안전성을 위한 뮤텍스입니다.

### Method

`garbage_dnn_output_collector(collect_garbage_job_time=)`: parameter `int`, no return

- 오래된 DNNOutput을 제거합니다.
- 매개변수:
  - `collect_garbage_job_time`: 최대 대기 시간 (초)
- 현재 시간과 DNNOutput 시작 시간을 비교하여 오래된 항목을 제거합니다.

`exist_dnn_output(subtask_info=)`: parameter `SubtaskInfo`, return `bool`

- SubtaskInfo을 통해 미리 도착한 DNNOutput이 존재하는지 확인합니다.
- 매개변수:
  - `subtask_info`: 확인할 서브태스크 정보
- 반환값:
  - DNNOutput 존재 여부

`add_dnn_output(subtask_info=, dnn_output=)`: parameter `SubtaskInfo, DNNOutput`, return `bool`

- 미리 도착한 DNNOutput을 추가합니다.
- 매개변수:
  - `subtask_info`: 서브태스크 정보
  - `dnn_output`: 미리 도착한 DNNOutput
- 반환값:
  - 추가 성공 여부 (이미 존재하는 경우 False)

`del_dnn_output(subtask_info=)`: parameter `SubtaskInfo`, no return

- DNNOutput을 제거합니다.
- 매개변수:
  - `subtask_info`: 제거할 서브태스크 정보

`pop_dnn_output(subtask_info=)`: parameter `SubtaskInfo`, return `DNNOutput`

- 미리 도착한 DNNOutput을 제거하고, 제거한 DNNOutput을 반환합니다.
- 매개변수:
  - `subtask_info`: 서브태스크 정보
- 반환값:
  - 제거한 DNNOutput
- 예외:
  - DNNOutput을 찾지 못한 경우 Exception 발생

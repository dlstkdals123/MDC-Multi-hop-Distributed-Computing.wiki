# communcation

통신을 위해 사용되는 객체들입니다.

## NodeLinkInfo

MDC의 링크 정보를 저장하는 객체입니다.
Controller가 일정시간마다 백로그 요청을 보낼 때, MDC가 해당 객체를 전송합니다.

### Attributes

`_ip`: str

- 해당 객체를 발행한 MDC의 IP입니다.
- Controller가 각 MDC마다 capacity을 추적합니다.

`_links`: Dict[LayerNodePair, float]

- MDC와 연결되어 있는 노드의 정보와 총 계산량을 포함합니다.

`_computing_capacity`: float

- MDC의 평균 계산량입니다.  
  증분으로 계산되며 단위는 GFLOPs/ms입니다.

`_transfer_capacity`: float

- MDC의 평균 전송량입니다.  
  증분으로 계산되며 단위는 KB/ms입니다.

## Performance

노드의 성능 정보를 저장하는 객체입니다.
MDC의 실제 성능 지표들을 추적하고 관리하는데 사용됩니다.

### Attributes

`_actual_queue_backlog`: float

- 실제 큐 백로그입니다. 단위는 KB/s입니다.
- `Q(t+1) = max[Q(t) - b(t), 0] + a(t)`

`_input`: float

- 입력량입니다. 단위는 KB/s입니다.

`_output`: float

- 출력량입니다. 단위는 KB/s입니다.

`_computing`: float

- 계산량입니다. 단위는 GFLOPs/s입니다.

### Methods

`is_empty()`: bool

- 모든 성능 지표가 0인지 확인합니다.
- 아무 작업도 시작하지 않은 노드는 모두 0이며, 이를 기록하지 않기 위해서 사용합니다.

## RequestBacklog

백로그를 요청하는 객체입니다.

### Attributes

어떠한 것도 포함하지 않습니다.

## RequestConfig

네트워크 정보를 요청하는 객체입니다.

### Attributes

`ip`: str

- 해당 객체를 발행한 MDC의 IP입니다.

# communcation
통신을 위해 사용되는 객체들입니다.

## NetworkPerformance
MDC의 GPU 사용량을 저장하는 객체입니다.  
Controller가 일정시간마다 네트워크 성능 요청을 보낼 때, MDC가 해당 객체를 전송합니다.  
현재는 사용하지 않아 삭제 예정입니다.  

### Attributes
`_gpu_capacity`: float
- GPU 사용량을 입력으로 받습니다.  
- GPU 사용량은 `spec/GPUUtilManager`가 현재 MDC가 사용한 GPU의 EMA입니다.
- 0.0 ~ 1.0 사이의 실수를 보장합니다.  

`_ip`: str
- 해당 객체를 발행한 MDC의 IP입니다.  
- Controller는 각 MDC마다 GPU 사용량을 추적합니다.


## NodeLinkInfo
MDC의 링크 정보를 저장하는 객체입니다.
Controller가 일정시간마다 백로그 요청을 보낼 때, MDC가 해당 객체를 전송합니다.

### Attributes
`_ip`: str
- 해당 객체를 발행한 MDC의 IP입니다.
- Controller가 각 MDC마다 링크 사용량, 계산량, 전송량을 추적합니다. 

`_links`: Dict[LayerNodePair, float]
- MDC와 연결되어 있는 노드의 정보와 총 계산량을 포함합니다.

`_computing_capacity`: float
- MDC의 평균 계산량입니다.  
증분으로 계산되며 단위는 GFLOPs/ms입니다.

`_transfer_capacity`: float
- MDC의 평균 전송량입니다.  
증분으로 계산되며 단위는 KB/ms입니다.


## RequestBacklog
백로그를 요청하는 객체입니다.

### Attributes
어떠한 것도 포함하지 않습니다.


## RequestConfig
네트워크 정보를 요청하는 객체입니다.

### Attributes
`ip`: str
- 해당 객체를 발행한 MDC의 IP입니다.


## RequestNetworkPerformance
네트워크 성능 정보를 요청하는 객체입니다.

### Attributes
어떠한 것도 포함하지 않습니다.
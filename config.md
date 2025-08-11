# config

다양한 정보를 포함하는 객체들입니다.  
아래는 예시입니다.

```json
{
  "Network": {
    "queue_name": "LRLO",
    "scheduling_algorithm": "scheduling/RandomSelection.py",
    "collect_garbage_job_time": 300,
    "jobs": {
      "test job 1": {
        "job_type": "dnn",
        "source": "192.168.1.5",
        "destination": "192.168.1.8"
      }
    },
    "network": {
      "192.168.1.5": ["192.168.1.6", "192.168.1.7"],
      "192.168.1.6": ["192.168.1.8"],
      "192.168.1.7": ["192.168.1.8"],
      "192.168.1.8": []
    },
    "router": ["192.168.1.5"],
    "models": {
      "192.168.1.5": [],
      "192.168.1.6": ["yolov5"],
      "192.168.1.7": ["yolov5"],
      "192.168.1.8": ["yolov5"]
    }
  },
  "Controller": {
    "experiment_name": "LRLO-JN-V-30000000",
    "sync_time": 1.0
  },
  "Model": {
    "yolov5": {
      "input_size": [1, 3, 320, 320]
    }
  }
}
```

## NetworkConfig

네트워크의 설정 정보를 저장하는 객체입니다.

### Attributes

`_queue_name`: 사용할 named pipe의 이름입니다.

`_scheduling_algorithm`: 스케줄링 알고리즘 상대경로입니다.

`_collect_garbage_job_time`: 가비지 컬렉션의 주기입니다. 단위는 초입니다.

`_jobs`: 작업 정보입니다.

- `test job 1`: 작업의 이름입니다.
- `job_type`: 해당 작업의 유형을 나타냅니다.
- `source`: 작업의 시작 위치를 결정합니다.
- `destination`: 작업의 도착 위치를 결정합니다.

`_network`: 노드들의 연결 정보입니다. 방향 그래프로 나타냅니다.  
결과적으로 아래와 같습니다.  
<img src="image/network_directed_graph.png" width="300" height="300"/>

`_router`: DNN 계산을 하지 않는 노드들의 IP입니다.

`_models`: 노드가 사용할 수 있는 모델입니다.

### Methods

`get_job_names()`: List[str]

- 모든 작업 이름의 리스트를 반환합니다.

`get_job_type(job_name: str)`: str

- 특정 작업의 유형을 반환합니다.

`get_job_source(job_name: str)`: str

- 특정 작업의 시작 위치를 반환합니다.

`get_job_destination(job_name: str)`: str

- 특정 작업의 도착 위치를 반환합니다.

`get_network_list()`: List[str]

- 네트워크에 있는 모든 노드 IP의 리스트를 반환합니다.

`get_network_neighbors(source_ip: str)`: List[str]

- 특정 노드와 연결된 이웃 노드들의 IP 리스트를 반환합니다.

`get_models(ip: str)`: List[str]

- 특정 노드가 사용할 수 있는 모델들의 리스트를 반환합니다.

## ControllerConfig

Controller의 설정 정보를 저장하는 객체입니다.

### Attributes

`_experiment_name`: 결과를 저장하는 폴더 이름에 사용됩니다.

`_sync_time`: 여러 네트워크 사용량(backlog 등)를 수집하는 주기입니다. 단위는 초입니다.

## ModelConfig

Model의 설정 정보를 저장하는 객체입니다.

### Attributes

`_model_configs`: 모델 이름과 모델 설정 정보를 저장합니다.

### Methods

`get_input_size(model_name: str)`: Tuple[int, ...]

- 특정 모델의 input_size를 반환합니다.

## SenderConfig

Sender의 설정 정보를 저장하는 객체입니다.  
아래는 예시입니다.

```json
{
  "frame_delay": 0.3
}
```

### Attributes

`_frame_delay`: 프레임 지연 시간입니다. 단위는 초입니다.

## MDCConfig

MDC의 설정 정보를 저장하는 객체입니다.  
아래는 예시입니다.

```json
{
  "computing_capacity": 9098,
  "interface_name": "이더넷",
  "wireless": false
}
```

### Attributes

`_computing_capacity`: MDC의 컴퓨팅 용량입니다.

`_interface_name`: MDC의 네트워크 인터페이스 이름입니다.

`_wireless`: MDC의 무선 여부입니다.

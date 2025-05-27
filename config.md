> 마지막 수정일: 2025-05-27  

Home: :link: [매뉴얼](Home)  

# config
다양한 정보를 포함하는 객체입니다.  
아래는 예시입니다.

```json
{
    "Controller": {
        "experiment_name": "LRLO_JN_V_30000000",
        "queue_name": "LRLO",
        "jobs": {
            "test job 1": {
                "job_type": "dnn",
                "model_name": "yolov5",
                "warmup": "True",
                "warmup_input": [1, 3, 320, 320],
                "split_points": [
                    [0, 0],
                    [0, 1],
                    [1, 2],
                    [2, 3],
                    [3, 4]
                ],
                "source": "192.168.1.5",
                "destination": "192.168.1.8"
            }
        },
        "network": {
            "192.168.1.5": ["192.168.1.6"],
            "192.168.1.6": ["192.168.1.8"],
            "192.168.1.7": ["192.168.1.8"],
            "192.168.1.8": []
        },
        "router": [
            "192.168.1.5"
        ],
        "scheduling_algorithm": "scheduling/Dijkstra.py",
        "sync_time": 1.0,
        "collect_garbage_job_time": 300
    },
    "MDC": {
        
    }
}
```

## Controller

### experiment_name
```json
"experiment_name": "LRLO_JN_V_30000000",
```
결과를 저장하는 폴더 이름에 사용됩니다.  

### queue_name
```json
"queue_name": "LRLO",
```
외부 프로세스와 통신할 때 필요한 named pipe의 이름입니다.  

### jobs
```json
"jobs": {
    "test job 1": {
        "job_type": "dnn",
        "model_name": "yolov5",
        "warmup": "True",
        "warmup_input": [1, 3, 320, 320],
        "split_points": [
            [0, 0],
            [0, 1],
            [1, 2],
            [2, 3],
            [3, 4]
        ],
        "source": "192.168.1.5",
        "destination": "192.168.1.8"
    }
},
```
네트워크에 있는 작업 정보입니다.  
- `test job 1`: 작업의 이름입니다.  
- `job_type`: 해당 작업의 유형을 나타냅니다.  
- `model_name`: 해당 작업을 처리할 모델입니다. `utils/utils.py`의 `load_model()`에 정의되어야 합니다.
- `warmup`: DNN의 warmup 여부를 결정합니다.
- `warmup_input`: warmup의 크기를 결정합니다.
- `split_points`: DNN을 split할 구간을 결정합니다.
- `source`: 작업의 시작 위치를 결정합니다.
- `destination`: 작업의 완료 위치를 결정합니다.

### network

```json
"network": {
    "192.168.1.5": ["192.168.1.6"],
    "192.168.1.6": ["192.168.1.8"],
    "192.168.1.7": ["192.168.1.8"],
    "192.168.1.8": []
},
```
네트워크 정보를 방향 그래프로 나타냅니다.  
결과적으로 아래와 같습니다.  
<img src="image/network_directed_graph.png" width="300" height="300"/>

### router
```json
"router": [
    "192.168.1.5"
],
```
router에 포함된 Node는 DNN을 계산하지 않습니다.  

- `scheduling_algorithm`: 스케줄링 알고리즘 이름.

- `sync_time`: 동기화 시간.

- `collect_garbage_job_time`: 가비지 컬렉션 작업 시간.
> 마지막 수정일: 2025-07-12  

Home: :link: [매뉴얼](Home)  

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
        "router": [
            "192.168.1.5"
        ],
        "Models": {
            "192.168.1.5": [],
            "192.168.1.6": ["yolov5"],
            "192.168.1.7": ["yolov5"],
            "192.168.1.8": ["yolov5"]
        }
    },
    "Controller": {
        "experiment_name": "LRLO_JN_V_30000000",
        "sync_time": 1.0
    },
    "Model": {
        "yolov5": {
            "warmup": "True",
            "warmup_input": [1, 3, 320, 320],
            "computing_ratio": 1.0,
            "transfer_ratio": 0.001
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
- `destination`: 작업의 완료 위치를 결정합니다.  

`_network`: 노드들의 연결 정보입니다. 방향 그래프로 나타냅니다.
결과적으로 아래와 같습니다.  
<img src="image/network_directed_graph.png" width="300" height="300"/>

`_router`: DNN 계산을 하지 않는 노드들의 IP입니다.  

`_models`: 노드가 사용할 수 있는 모델입니다.  


## ControllerConfig
Controller의 설정 정보를 저장하는 객체입니다.  

### Attributes
`experiment_name`: 결과를 저장하는 폴더 이름에 사용됩니다.  

`sync_time`: 여러 네트워크 사용량(backlog 등)를 수집하는 주기입니다. 단위는 초입니다.  


## ModelConfig
Model의 설정 정보를 저장하는 객체입니다.

### Attributes
`_model_configs`: 모델 이름과 정보를 저장하는 딕셔너리입니다.  
- `warmup`: 모델의 warmup 여부입니다.  
- `warmup_input`: 모델의 warmup의 input입니다. `warmup`이 `True`인 경우에 필수입니다.   
- `computing_ratio`: 모델의 계산비율입니다.  
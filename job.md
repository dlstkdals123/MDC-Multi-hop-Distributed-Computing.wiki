# job

작업들과 관련된 모든 객체를 포함합니다.  
뿐만 아니라, 작업들을 관리하는 `JobManager`와 capacity을 추적하는 `CapacityManager`가 있습니다.

## JobInfo

실제 수행할 작업에 대한 모든 정보를 가지고 있는 객체입니다.  
Sender가 `NetworkConfig`을 바탕으로 작업을 지속적으로 생성합니다.  
각각의 `JobInfo`는 고유합니다. 식별자는 시간입니다.

### Attributes

`_job_name`, `job_type`, `source_ip`, `terminal_ip`: NetworkConfig의 jobs의 attributes입니다. 다음을 참조하세요. :link: [NetworkConfig](config#NetworkConfig)

`_input_bytes`: float (KByte)

- 작업의 초기 input에 대한 bytes 수 입니다.
- Sender가 작업을 보낼 때, 자신의 frame을 기준으로 input_bytes을 설정합니다.

`_start_time`: int (nanosecond)

- 작업의 시작 시간입니다.
- 작업을 식별하기 위해서 사용됩니다.
- 작업이 너무 오랫동안 완료되지 않았을 경우에 가비지 컬렉션을 위해서도 사용됩니다.

`_delimeter`: str

- Job의 식별자를 만들 때 사용되는 delimeter입니다.
- 예시: `test job 1_1752731146726398976`

## SubtaskInfo

`SubtaskInfo`란 하나의 `JobInfo`을 바탕으로 작게 분할한 것을 말합니다.

예시로 `source_ip` = 192.168.1.5, `terminal_ip` = 192.168.1.8라는 JobInfo에 대해서  
`192.168.1.7` 노드에서 계산을 진행하는 여러 개의 임의의 `SubtaskInfo`가 생성될 수 있습니다. 예시는 3개입니다.  
0: (transmission) 192.168.1.5 -> 192.168.1.7  
1: (computing) 192.168.1.7, model: `yolov5`  
2: (transmission) 192.168.1.7 -> 192.168.1.8

`JobInfo`을 상속받습니다.
Sender가 `JobInfo`을 Controller에게 보내면, Controller는 Scheduling하여 여러 `SubtaskInfo`을 생성합니다.  
생성된 `SubtaskInfo`을 수행할 노드에게 모두 전달합니다.  
노드는 작업 결과물을 받으면 `SubtaskInfo`을 참고하여 수행합니다.  
모든 작업이 완료된다면 최종 결과물을 Controller에게 전송합니다.

### Attributes

`_source_layer_node`: LayerNode

- 시작 노드입니다.
- 노드는 ip와 사용가능한 model의 이름들을 가지고 있습니다.

`_destination_layer_node`: LayerNode

- 도착 노드입니다.

`_model_name`: str

- `SubtaskInfo`가 computing이라면 이번 계산에 사용할 모델 이름입니다.
- `SubtaskInfo`가 transmission이라면 마지막으로 사용한 모델 이름입니다.  
  직전에 사용한 모델 이름을 통해 전송량을 구할 수 있기 때문에 저장됩니다.

`_primary_path_index`: int

- 현재 진행중인 인덱스입니다.
- 하나의 `JobInfo`에 해당하는 여러 작업들을 서로 구별하기 위해 사용됩니다.

`_terminal_index`: int

- 종착지 인덱스입니다.
- `_primary_path_index`와 비교하여 `SubtaskInfo`가 `JobInfo`의 마지막인지 확인합니다.
- 마지막이라면, Controller에게 결과값을 전달합니다.

### Method

`get_subtask_id()`: no parameter, return str

- 고유한 id을 반환합니다.
- 예시: `test job 1_1752732013445656064_192.168.1.5_0`
  - 작업 id: `test job 1_1752732013445656064`
  - 시작 노드의 ip: `192.168.1.5`
  - 현재 인덱스: `0`

`get_link()`: no parameter, return LayerNodePair

- `source_layer_node`와 `destination_layer_node`의 쌍을 반환합니다.
- 노드끼리의 backlogs을 저장할 때 사용됩니다.

`set_next_source()`: no parameter, no return

- index을 비교하여 마지막이 아니라면 `destination_layer_node`을 `source_layer_node`로 복사합니다.
- `subtask_id`는 `source_layer_node`을 기준으로 정해지기 때문에, `source_layer_node`로 복사함으로써 다음 `SubtaskInfo`로 인식됩니다.
- 모든 노드를 transmission 하기 전에 항상 해당 함수를 호출해야 합니다.

`is_computing`: no parameter, return bool

- 현재 `SubtaskInfo`가 계산인 지 여부를 반환합니다.
- 모든 `SubtaskInfo`는 계산과 전송 둘 중 하나입니다.
- 계산을 판단하는 기준은 현재 `source_layer_node`와 `destination_layer_node`이 같은 노드라는 것을 말합니다.

`is_trasmission`: no parameter, return bool

- 현재 `SubtaskInfo`가 전송인 지 여부를 반환합니다.
- `is_computing`와 항상 다른 값을 반환합니다.

`is_terminated`: no parameter, return bool

- 현재 `SubtaskInfo`가 종료되었는 지 여부를 반환합니다.
- 더 이상 노드에서의 계산, 전송을 하지 않습니다.

## JobManager

모든 작업을 관리하는 클래스입니다.  
`VirtualQueue`을 통해 서브태스크를 관리합니다.
`AheadOutputQueue`을 통해 DNNOutput을 관리합니다.  
작동 방식은 다음을 참조하세요. :link: [MDC-동작방식](program#MDC-동작방식)

### Attributes

`_device`: str

- 계산할 데이터를 올릴 위치를 정합니다. (cpu or cuda)
- `DNNModels`에서 모델을 올릴 위치를 결정합니다. 뿐만 아니라 전송량을 계산하는 데도 사용됩니다.

`_network_config`: NetworkConfig

- NetworkConfig로부터 가비지 컬렉션 시간을 얻습니다.

`_model_config`: ModelConfig

- `DNNModels`을 초기화하기 위해서 사용합니다.

`_dnn_models`: DNNModels

- 실행이 가능한 `DNNSubtask`을 만들기 위해서 사용합니다.
- 실행을 위한 Model 뿐만 아니라, capacity도 계산하기 위해서 사용합니다.

`_virtual_queue`: VirtualQueue

- `DNNSubtask`을 저장하기 위해서 사용합니다.

`_ahead_of_time_outputs`: AheadOutputQueue

- `DNNOutput`을 저장하기 위해서 사용합니다.
- 일반적으로는 `DNNSubtask`가 먼저 오지만, `DNNOutput`이 먼저 오는 경우 대기하는 큐입니다.

### Method

`is_subtask_exists(output=)`: parameter `DNNOutput`, return bool

- `DNNOutput`에 해당하는 `Subtask`가 있는 지 여부를 반환합니다.
- `DNNOutput`을 저장하는 큐는 `AheadOutputQueue`이므로 해당 큐에 접근합니다.

`is_dnn_output_exists(subtask_info=)`: parameter `SubtaskInfo`, return bool

- `SubtaskInfo`에 해당하는 `DNNOutput`이 있는 지 여부를 반환합니다.
- `SubtaskInfo`을 저장하는 큐는 `VirtualQueue`이므로 해당 큐에 접근합니다.

`update_dnn_output(dnn_output=)`: parameter `DNNOutput`, no return

- `DNNOutput`이 가지고 있는 `SubtaskInfo`을 업데이트합니다. 아래와 같은 상황에서 필요합니다.

  - 다른 노드에서 막 전송한 `DNNOutput`은 잘못된 `SubtaskInfo`을 가지고 있습니다.
  - 방금 막 계산을 마친 `DNNOutput`은 잘못된 `SubtaskInfo`을 가지고 있습니다.

- (사진 추가 예정)

`pop_dnn_output(subtask_info=)`: parameter `SubtaskInfo`, return `DNNOutput`

- `AheadOutputQueue`에서 `SubtaskInfo`에 해당하는 `DNNOutput`을 제거하고 반환합니다.
- `VirtualQueue`는 모든 `SubtaskInfo`에 대해서 backlogs을 추적합니다.  
  따라서 순서와 상관없이 도착한 모든 `SubtaskInfo`는 항상 저장됩니다.
- 그와 반대로, `AheadOutputQueue`는 `SubtaskInfo`보다 먼저 도착한 `DNNOutput`을 단순히 보관하는 용도입니다.

`get_backlogs()`: no parameter, return `Dict[LayerNodePair, float]`

- 지금까지 저장한 `SubtaskInfo`는 `VirtualQueue`에서 link 기준으로 backlogs가 저장되고 있었습니다.
- link란 시작노드와 끝노드의 쌍을 말합니다.  
  link가 계산이라면 계산량(GFLOPs)을, 전송이라면 전송량(KB)을 backlogs로 누적해서 저장합니다.
- 해당 backlogs을 반환합니다.

`init_garbage_subtask_collector()`: no parameter, no return

- 가비지 컬렉터를 초기화합니다.
- 두 개의 스레드를 생성합니다:

  - `_garbage_subtask_collector`: 오래된 서브태스크를 정리하는 스레드
  - `_garbage_dnn_output_collector`: 오래된 DNNOutput을 정리하는 스레드

- 각 스레드는 `NetworkConfig`의 `collect_garbage_job_time` 간격으로 실행됩니다.

`run(output=)`: parameter `DNNOutput`, return `Tuple[DNNOutput, float]`

- 서브태스크를 실행하고 결과와 capacity를 반환합니다.
- 서브태스크가 계산일 경우 단위 시간당 계산량을 반환합니다. (GFLOPs/ms)
- 서브태스크가 전송일 경우 단위 시간당 전송량을 반환합니다. (KB/ms)
- 실행 과정:
  1. `VirtualQueue`에서 해당하는 `DNNSubtask`를 가져옵니다.
  2. 입력 데이터를 지정된 디바이스(cpu/cuda)로 이동시킵니다.
  3. `DNNSubtask`를 실행합니다.
  4. 실행 시간을 측정하여 capacity를 계산합니다.

`add_subtask(subtask_info=)`: parameter `SubtaskInfo`, no return

- 서브태스크 정보를 바탕으로 `DNNSubtask` 객체를 생성하고 가상큐에 추가합니다.
- 생성 과정:
  1. 모델 이름에 따라 해당 모델을 가져옵니다.
  2. 계산용 capacity를 설정합니다.
  3. 전송용 capacity를 설정합니다.
  4. `DNNSubtask` 객체를 생성합니다.
  5. `VirtualQueue`에 추가합니다.

`add_dnn_output(previous_dnn_output=)`: parameter `DNNOutput`, no return

- 미리 도착한 DNNOutput을 대기큐에 추가합니다.
- 일반적으로는 `SubtaskInfo`가 먼저 도착하지만, 네트워크 지연 등으로 인해 `DNNOutput`이 먼저 도착할 수 있습니다.
- 이러한 경우 `AheadOutputQueue`에 저장하여 나중에 해당하는 `SubtaskInfo`가 도착할 때까지 대기합니다.

## DNNSubtask

실제 딥러닝 작업을 수행하는 실행 단위입니다.  
하나의 작업(JobInfo)이 여러 개의 서브태스크로 분할되어 각각이 독립적으로 실행됩니다.

### Attributes

`_subtask_info`: SubtaskInfo

- 이 서브태스크가 수행할 작업의 상세 정보입니다.

`_dnn_model`: torch.nn.Module

- 실행할 딥러닝 모델입니다. 계산 작업일 때만 사용됩니다.

`_computing_capacity`: float

- 이 서브태스크의 계산량입니다. (GFLOPs)
- 전송인 경우 0입니다.

`_transfer_capacity`: float

- 이 서브태스크의 전송량입니다. (KB)
- 계산인 경우 0입니다.
- 초기 서브태스크의 전송량은 이미지의 크기입니다.

### Method

`get_backlog()`: no parameter, return float

- 현재 서브태스크의 작업량을 반환합니다.
- 계산 작업이면 계산량을, 전송 작업이면 전송량을 반환합니다.

`run(data=)`: parameter torch.Tensor, return DNNOutput

- 실제 작업을 수행합니다.
- 계산 작업의 경우: 모델에 입력을 주고 결과를 반환합니다.
- 전송 작업의 경우: 입력 데이터를 그대로 객체로 감싸 반환합니다.
- 모든 결과는 CPU 메모리로 이동시켜 네트워크 전송이 가능하도록 합니다.

## CapacityManager

노드의 실제 성능을 실시간으로 측정하고 관리합니다.  
네트워크 스케줄링에서 정확한 성능 정보를 제공하기 위해 사용됩니다.

### Attributes

`_sample_num`: int

- 성능 측정에 사용할 샘플 개수입니다.

`_last_sent`: float

- 이전 측정 시점의 네트워크 전송량입니다.

`_last_transfer_time`: float

- 이전 측정 시점의 시간입니다.
- 전송량을 계산할 때 갱신합니다.

`_computing_count`: int

- 계산 성능 측정 횟수입니다.
- 평균 계산에 사용됩니다.

`_computing_capacity_avg`: float

- 현재까지 측정된 계산 성능의 평균입니다. (GFLOPs/ms)

`_transfer_count`: int

- 전송 성능 측정 횟수입니다.
- 평균 계산에 사용됩니다.

`_transfer_capacity_avg`: float

- 현재까지 측정된 전송 성능의 평균입니다. (KB/ms)

### Method

`update_transfer_capacity()`: no parameter, no return

- 현재 네트워크 전송 성능을 측정하고 평균을 업데이트합니다.
- 시스템의 네트워크 카운터를 읽어서 실제 전송량을 계산합니다.

`_check_and_get_current_transfer_capacity()`: no parameter, no return

- 마지막 전송시점부터 현재까지 전송량을 측정하고, 이를 시간으로 나누어 평균 전송량을 계산합니다.
- 마지막 전송량과 전송시점을 갱신합니다.

`update_computing_capacity(computing_capacity=)`: parameter float, no return

- 새로 측정된 계산 성능을 평균에 반영합니다.

## DNNModels

사용 가능한 모든 딥러닝 모델을 관리하고 각 모델의 성능 특성을 미리 측정해둡니다.

### Attributes

`_models`: Dict[str, torch.nn.Module]

- 모델 이름과 실제 모델 객체의 매핑입니다.

`_computing`: Dict[str, float]

- 각 모델의 계산량입니다. (GFLOPs)

`_transfer`: Dict[str, float]

- 각 모델의 전송량(출력량)입니다. (KB)

### Method

`get_model(model_name=)`: parameter str, return torch.nn.Module

- 요청된 모델을 반환합니다.

`get_computing(model_name=)`: parameter str, return float

- 해당 모델의 계산 복잡도를 반환합니다.

`get_transfer(model_name=)`: parameter str, return float

- 해당 모델의 출력 크기를 반환합니다.

### 초기화 과정

시스템 시작 시 모든 모델을 로드하고 성능을 측정합니다:

1. 설정된 모든 모델을 메모리에 로드합니다.
2. 각 모델에 대해 계산 복잡도(FLOPs)를 측정합니다.
3. 각 모델에 더미 입력을 주고 출력 크기를 측정합니다.
4. 이 정보들을 저장하여 스케줄링 시 빠르게 참조할 수 있도록 합니다.

## DNNOutput

딥러닝 모델의 실행 결과를 담는 컨테이너입니다. 네트워크를 통해 다른 노드로 전송될 수 있도록 설계되었습니다.

### Attributes

`_output`: torch.Tensor

- 모델의 실제 출력 결과입니다.

`_subtask_info`: SubtaskInfo

- 이 출력이 어떤 작업의 결과인지 식별하는 정보입니다.

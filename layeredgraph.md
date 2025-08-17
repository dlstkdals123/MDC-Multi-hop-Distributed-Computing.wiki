# layeredgraph

네트워크 토폴로지를 계층적 그래프 구조로 표현하고 관리합니다.
노드 간의 연결 관계, 백로그 정보, 성능 정보를 저장하며 스케줄링 알고리즘을 통해 작업 경로를 계산합니다.

## LayeredGraph

노드 또는 링크로 이루어진 그래프를 관리하는 클래스입니다.  
네트워크 토폴로지, 노드, 링크, 스케줄링 알고리즘 등을 초기화하고 관리합니다.  
각 링크의 백로그 및 성능 정보를 저장하며, 스케줄링 알고리즘을 통해 경로를 계산합니다.

### Attributes

`_network_config`: NetworkConfig

- 네트워크 설정 정보입니다.
- 네트워크 토폴로지와 노드 정보를 포함합니다.

`_dnn_models`: DNNModels

- 모델 모음입니다.
- 스케줄링 시 모델 정보를 참조합니다.

`_layered_graph`: Dict[LayerNode, List[LayerNode]]

- 노드와 노드의 이웃 노드들을 저장하는 그래프입니다.
- 편의상 자기 자신도 이웃 노드에 포함됩니다.

`_layered_graph_backlog`: Dict[LayerNodePair, float]

- 노드들의 쌍으로 이루어진 링크와 해당 링크의 백로그를 저장하는 그래프입니다.
- 계산 작업의 경우 GFLOPs, 전송 작업의 경우 KB 단위로 저장됩니다.

`_performances`: Dict[LayerNode, Performance]

- 노드의 성능 정보를 저장합니다.
- 각 노드의 입력량, 출력량, 계산량, 큐 백로그를 포함합니다.

`_scheduling_algorithm`:

- 스케줄링 알고리즘 객체입니다.
- 동적으로 import되어 초기화됩니다.

### Method

`set_backlogs(links=)`: parameter `Dict[LayerNodePair, float]`, no return

- 링크별 백로그 정보를 받아 그래프를 갱신합니다.
- 매개변수:
  - `links`: 각 링크와 해당 백로그 값

`set_performance(node_ip=, performance=)`: parameter `str, Performance`, no return

- 노드의 성능 정보를 받아 그래프를 갱신합니다.
- 매개변수:
  - `node_ip`: 노드의 IP 주소
  - `performance`: 노드의 성능 정보

`schedule(job_info=)`: parameter `JobInfo`, return `List[Tuple[LayerNodePair, str]]`

- 스케줄링 알고리즘을 이용해 작업의 경로를 계산합니다.
- 현재는 RandomSelection 알고리즘만 지원합니다.
- 매개변수:
  - `job_info`: 작업 정보
- 반환값:
  - (링크, 모델명) 튜플의 리스트

`get_links(layer_node_ip=)`: parameter `str`, return `List[LayerNodePair]`

- 특정 노드의 링크 정보를 반환합니다.
- 해당 노드와 연결된 모든 이웃 노드와의 링크를 반환합니다.
- 매개변수:
  - `layer_node_ip`: 노드의 IP 주소
- 반환값:
  - 자신을 포함한 링크 정보의 리스트

## LayerNode

네트워크의 개별 노드를 나타내는 클래스입니다.  
노드의 IP 주소와 사용 가능한 모델 정보를 포함합니다.

### Attributes

`_ip`: str

- 노드의 IP 주소입니다.

`_models`: List[str]

- 해당 노드에서 사용 가능한 모델 이름들의 리스트입니다.

## LayerNodePair

두 노드 간의 연결을 나타내는 클래스입니다.  
링크의 시작 노드와 끝 노드 정보를 포함합니다.

### Attributes

`_source`: LayerNode

- 링크의 시작 노드입니다.

`_destination`: LayerNode

- 링크의 끝 노드입니다.

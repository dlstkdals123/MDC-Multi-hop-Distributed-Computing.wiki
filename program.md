# program

## MDC

MDC는 분산 딥러닝 작업을 처리하는 노드 프로그램입니다.  
네트워크를 통해 Controller와 통신하며, 서브태스크를 실행하고 결과를 전송합니다.

### Attributes

`sub_configs`: dict

- MQTT 구독 설정입니다.
- IP, 포트, 토픽 목록을 포함합니다.

`pub_configs`: list

- MQTT 발행 설정입니다.

`_address`: str

- 현재 노드의 IP 주소입니다.
- eth0, wlan0 인터페이스에서 자동으로 감지됩니다.

`_node_info`: RequestConfig

- 노드 정보를 담고 있는 객체입니다.
- Controller에게 설정을 요청할 때 사용됩니다.

`_controller_publisher`: MQTTclient.Publisher

- Controller와 통신하기 위한 MQTT 발행자입니다.

`_node_publisher`: dict

- 이웃 노드들과 통신하기 위한 MQTT 발행자들의 딕셔너리입니다.
- 키는 이웃 노드 IP, 값은 Publisher 객체입니다.

`topic_dispatcher`: dict

- MQTT 토픽별 핸들러 함수를 매핑합니다.
- job/dnn, job/subtask_info, mdc/config, mdc/node_info, mdc/finish 토픽을 처리합니다.

`topic_dispatcher_checker`: dict

- 각 토픽 처리 전에 필요한 조건을 확인하는 함수들을 매핑합니다.
- 네트워크 설정, 모델 설정, JobManager 존재 여부를 확인합니다.

`_network_config`: NetworkConfig

- 네트워크 설정 정보입니다.
- Controller로부터 받아옵니다.

`_model_config`: ModelConfig

- 모델 설정 정보입니다.
- Controller로부터 받아옵니다.

`_mdc_config`: MDCConfig

- MDC 노드의 로컬 설정입니다.
- computing_capacity, interface_name, wireless 설정을 포함합니다.

`_job_manager`: JobManager

- 작업을 관리하는 JobManager 객체입니다.
- 설정을 받은 후 초기화됩니다.

`_neighbors`: list

- 이웃 노드들의 IP 주소 목록입니다.

`_backlogs_zero_flag`: bool

- 백로그가 0인지 확인하는 플래그입니다.

`_performance_manager`: PerformanceManager

- 노드의 성능을 모니터링하는 객체입니다.

`_computing_capacity`: float

- 노드의 계산 용량입니다. (GFLOPs/s)

`_transfer_capacity`: float

- 노드의 전송 용량입니다. (KB/s)

### Method

`init_config()`: no parameter, no return

- MDC 설정 파일을 로드합니다.
- 파일이 없으면 기본 설정으로 생성합니다.
- 네트워크 용량을 초기화합니다.

`request_config()`: no parameter, no return

- Controller에게 네트워크 및 모델 설정을 요청합니다.
- 설정을 받을 때까지 2초마다 반복 요청합니다.

`handle_subtask_info(topic=, data=, publisher=)`: parameter `str, bytes, Any`, no return

- SubtaskInfo 토픽을 처리합니다.
- 서브태스크 정보를 JobManager에 추가합니다.
- 해당하는 DNNOutput이 이미 있다면 즉시 실행합니다.

`handle_config(topic=, data=, publisher=)`: parameter `str, bytes, Any`, no return

- 설정 토픽을 처리합니다.
- 네트워크 및 모델 설정을 받아 JobManager를 초기화합니다.
- 이웃 노드들과의 연결을 설정합니다.

`_init_node_publisher()`: no parameter, no return

- 이웃 노드들과의 MQTT 연결을 초기화합니다.
- 각 이웃 노드에 대한 Publisher 객체를 생성합니다.

`_init_capacity()`: no parameter, no return

- 노드의 계산 및 전송 용량을 초기화합니다.
- MDC 설정과 네트워크 인터페이스 정보를 사용합니다.

`handle_request_backlog(topic=, data=, publisher=)`: parameter `str, bytes, Any`, no return

- 백로그 요청 토픽을 처리합니다.
- JobManager의 백로그를 업데이트하고 현재 백로그 정보를 반환합니다.
- 성능 정보를 Controller에게 전송합니다.

`check_network_config_exists(data=)`: parameter `Any`, return `bool`

- 네트워크 설정이 존재하는지 확인합니다.

`check_model_config_exists(data=)`: parameter `Any`, return `bool`

- 모델 설정이 존재하는지 확인합니다.

`check_job_manager_exists(data=)`: parameter `Any`, return `bool`

- JobManager가 존재하는지 확인합니다.

`handle_dnn(topic=, data=, publisher=)`: parameter `str, bytes, Any`, no return

- DNN 작업 토픽을 처리합니다.
- DNNOutput을 역직렬화하고 입력 크기를 계산합니다.
- 성능 모니터링을 위해 입력량을 기록합니다.

`handle_finish(topic=, data=, publisher=)`: parameter `str, bytes, Any`, no return

- 종료 토픽을 처리합니다.
- 5초 후 프로그램을 종료합니다.

`run_dnn(dnn_output=)`: parameter `DNNOutput`, no return

- DNN 작업을 실행합니다.
- 서브태스크가 종료 노드인지 확인합니다.
- SubtaskInfo가 도착했는지 확인하고, 없다면 AheadOutputQueue에 저장합니다.
- 계산 또는 전송 작업을 수행합니다.

### MDC-동작방식

크게 두 가지 방식으로 작동됩니다.

#### `SubtaskInfo`가 `DNNOutput`보다 먼저 도착한 경우 (정상적인 경우)

1. 먼저 도착한 `SubtaskInfo`을 `VirtualQueue`에 저장합니다.
2. 나중에, `DNNOutput`가 도착합니다.
3. 도착한 `DNNOutput`에 해당하는 `Subtask`가 있는 지 확인합니다.
4. 해당하는 `Subtask`을 통해 `DNNOutput`을 처리합니다.
5. 결과로 나온 `DNNOutput`이 computing인지, transfer인지 구별합니다.  
   5-1. computing이라면, 다시 3번으로 돌아갑니다.  
   5-2. transfer이라면, 해당하는 노드 또는 Controller에게 전송합니다.

#### `DNNOutput`가 `SubtaskInfo`보다 먼저 도착한 경우 (네트워크 지연 등)

1. 도착한 `DNNOutput`에 해당하는 `Subtask`가 있는 지 확인합니다.
2. 해당하는 `Subtask`가 없다면 `DNNOutput`을 `AheadOutputQueue`에 저장합니다.
3. 나중에, `SubtaskInfo`가 도착합니다.
4. 도착한 `SubtaskInfo`에 해당하는 `DNNOutput`가 있는 지 확인합니다.
5. `AheadOutputQueue`에서 꺼내어 `DNNOutput`을 통해 즉시 작업을 실행합니다.

## VideoSender

VideoSender는 MDC를 상속받아 비디오 스트리밍 작업을 처리하는 클래스입니다.  
비디오 프레임을 지속적으로 생성하고, Controller에게 작업 스케줄링을 요청하며, 서브태스크가 도착하면 즉시 실행합니다.

### Attributes

`_address`: str

- 현재 노드의 IP 주소입니다.
- eth0, wlan0 인터페이스에서 자동으로 감지됩니다.

`_frame`: numpy.ndarray

- 현재 비디오 프레임입니다.
- 320x320x3 크기로 리사이즈된 프레임을 저장합니다.

`_job_name`: str

- 작업의 이름입니다.
- 네트워크 설정에서 작업 타입과 목적지를 결정하는 데 사용됩니다.

`_job_info`: JobInfo

- 현재 작업의 정보를 담고 있는 객체입니다.
- 프레임 전송 시마다 새로 생성됩니다.

`_frame_list`: dict

- 작업 ID와 프레임을 매핑하는 딕셔너리입니다.
- 서브태스크 실행 시 해당 프레임을 찾는 데 사용됩니다.

`_sender_config`: SenderConfig

- VideoSender의 설정 정보입니다.
- frame_delay 등의 설정을 포함합니다.

`_performance_manager`: PerformanceManager

- 노드의 성능을 모니터링하는 객체입니다.

### Method

`_init_sender_config()`: no parameter, no return

- VideoSender 설정 파일을 로드합니다.
- 파일이 없으면 기본 설정으로 생성합니다.
- frame_delay 등의 설정을 초기화합니다.

`init_job_info(input_bytes=)`: parameter `float`, no return

- 새로운 작업 정보를 초기화합니다.
- 매개변수:
  - `input_bytes`: 입력 프레임의 크기 (KB)
- 작업 이름, 타입, 소스 IP, 목적지, 시작 시간을 설정합니다.

`handle_subtask_info(topic=, data=, publisher=)`: parameter `str, bytes, Any`, no return

- SubtaskInfo 토픽을 처리합니다. (MDC의 메서드를 오버라이드)
- 서브태스크 정보를 JobManager에 추가합니다.
- 현재 노드가 소스 노드인 경우 즉시 프레임을 처리하고 다음 노드로 전송합니다.

`stream_player()`: no parameter, no return

- 비디오 스트리밍을 담당하는 스레드 함수입니다.
- JN.mp4 파일을 30fps로 재생하며 320x320 크기로 리사이즈합니다.
- 비디오가 끝나면 처음부터 다시 재생합니다.

`start()`: no parameter, no return

- VideoSender의 메인 실행 함수입니다.
- 설정을 기다리고, 사용자 입력을 받은 후 비디오 스트리밍을 시작합니다.
- 설정된 간격으로 프레임을 전송합니다.

`wait_until_can_send()`: no parameter, no return

- 작업 전송이 가능할 때까지 대기합니다.
- JobManager와 NetworkConfig가 초기화될 때까지 1초마다 확인합니다.

`run_camera_streamer()`: no parameter, no return

- 비디오 스트리밍 스레드를 시작합니다.
- 별도 스레드에서 `stream_player` 함수를 실행합니다.

`send_frame()`: no parameter, no return

- 현재 프레임을 작업으로 전송합니다.
- 프레임 크기를 계산하고 JobInfo를 생성합니다.
- Controller에게 작업 스케줄링을 요청합니다.

## Controller

Controller는 전체 분산 딥러닝 시스템을 관리하는 중앙 제어 프로그램입니다.  
MDC 노드들에게 설정을 제공하고, 작업 스케줄링을 수행하며, 시스템의 성능과 백로그를 모니터링합니다.

### Attributes

`sub_configs`: dict

- MQTT 구독 설정입니다.
- IP, 포트, 토픽 목록을 포함합니다.

`pub_configs`: list

- MQTT 발행 설정입니다.

`_address`: str

- 현재 노드의 IP 주소입니다.
- eth0, wlan0 인터페이스에서 자동으로 감지됩니다.

`topic_dispatcher`: dict

- MQTT 토픽별 핸들러 함수를 매핑합니다.
- mdc/config, mdc/node_info, job/request_scheduling, job/response, mdc/finish 토픽을 처리합니다.

`topic_dispatcher_checker`: dict

- 각 토픽 처리 전에 필요한 조건을 확인하는 함수들을 매핑합니다.
- Controller는 별도의 체커가 필요하지 않습니다.

`_latency_log_path`: str

- 지연 시간 로그 파일의 경로입니다.
- 실험 결과를 저장하는 폴더에 생성됩니다.

`_backlog_log_path`: str

- 백로그 로그 파일의 경로입니다.
- 실험 결과를 저장하는 폴더에 생성됩니다.

`_path_log_path`: str

- 경로 로그 파일의 경로입니다.
- 실험 결과를 저장하는 폴더에 생성됩니다.

`_network_config`: NetworkConfig

- 네트워크 설정 정보입니다.
- 설정 파일에서 로드됩니다.

`_controller_config`: ControllerConfig

- Controller의 설정 정보입니다.
- 실험 이름, 동기화 시간 등을 포함합니다.

`_model_config`: ModelConfig

- 모델 설정 정보입니다.
- 설정 파일에서 로드됩니다.

`_layered_graph`: LayeredGraph

- 네트워크 토폴로지를 관리하는 레이어드 그래프입니다.
- 스케줄링과 백로그 추적에 사용됩니다.

`_job_list`: Dict[str, int]

- 작업 ID와 시작 시간을 매핑하는 딕셔너리입니다.
- 작업의 지연 시간을 계산하는 데 사용됩니다.

`_job_list_mutex`: threading.Lock

- 작업 리스트에 대한 스레드 안전성을 보장하는 뮤텍스입니다.

`_is_first_scheduling`: bool

- 첫 번째 스케줄링인지 확인하는 플래그입니다.

`_last_job_id`: str

- 마지막 작업의 ID입니다.
- 프로그램 종료 시 사용됩니다.

`_job_info_dummy`: JobInfo

- 첫 번째 작업 정보를 저장하는 더미 객체입니다.

### Method

`init_config()`: no parameter, no return

- 설정 파일을 로드합니다.
- 네트워크, Controller, 모델 설정을 초기화합니다.

`init_path()`: no parameter, no return

- 실험 결과를 저장할 폴더와 파일 경로를 초기화합니다.
- 실험 이름과 현재 시간을 기반으로 폴더를 생성합니다.

`init_layered_graph()`: no parameter, no return

- 레이어드 그래프를 초기화합니다.
- 네트워크 설정과 모델 설정을 기반으로 그래프를 구성합니다.

`init_garbage_job_collector()`: no parameter, no return

- 오래된 작업을 정리하는 가비지 컬렉터를 초기화합니다.
- 별도 스레드에서 실행됩니다.

`garbage_job_collector()`: no parameter, no return

- 오래된 작업을 정리하는 가비지 컬렉터입니다.
- 설정된 시간 간격으로 실행되어 완료되지 않은 작업을 제거합니다.

`init_sync_backlog()`: no parameter, no return

- 백로그 동기화를 초기화합니다.
- 별도 스레드에서 실행됩니다.

`sync_backlog()`: no parameter, no return

- 모든 노드의 백로그 정보를 주기적으로 수집합니다.
- 설정된 동기화 시간 간격으로 실행됩니다.

`handle_config(topic=, payload=, publisher=)`: parameter `str, bytes, Any`, no return

- 설정 요청 토픽을 처리합니다.
- MDC 노드로부터 설정 요청을 받아 네트워크 및 모델 설정을 전송합니다.

`handle_node_info(topic=, payload=, publisher=)`: parameter `str, bytes, Any`, no return

- 노드 정보 토픽을 처리합니다.
- MDC 노드로부터 백로그 및 성능 정보를 받아 레이어드 그래프를 업데이트합니다.
- 백로그와 성능 정보를 로그 파일에 저장합니다.

`handle_request_scheduling(topic=, payload=, publisher=)`: parameter `str, bytes, Any`, no return

- 작업 스케줄링 요청 토픽을 처리합니다.
- 작업 정보를 받아 스케줄링 알고리즘을 통해 경로를 계산합니다.
- 계산된 경로를 바탕으로 SubtaskInfo를 생성하여 각 노드에 전송합니다.

`handle_response(topic=, payload=, publisher=)`: parameter `str, bytes, Any`, no return

- 작업 응답 토픽을 처리합니다.
- 완료된 작업의 지연 시간을 계산하고 로그에 저장합니다.
- 마지막 작업이 완료되면 모든 노드에 종료 신호를 전송합니다.

`notify_finish()`: no parameter, no return

- 모든 노드에 종료 신호를 전송합니다.
- mdc/finish 토픽을 통해 각 노드에 종료 메시지를 보냅니다.

`handle_finish(topic=, payload=, publisher=)`: parameter `str, bytes, Any`, no return

- 종료 토픽을 처리합니다.
- 마지막 작업의 ID를 저장합니다.

`start()`: no parameter, no return

- Controller의 메인 실행 함수입니다.
- 가비지 컬렉터와 백로그 동기화를 시작합니다.

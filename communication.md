> 마지막 수정일: 2025-06-03  

Home: :link: [매뉴얼](Home)  

# communcation
통신을 위해 사용되는 객체들입니다.

## NetworkInfo
Controller가 실행될 때 Config.json의 내용을 저장하는 객체입니다.  
MDC가 네트워크 정보 요청을 보낼 때, Controller가 해당 객체를 전송합니다.

### Attributes
`config.json`의 `NetworkInfo` 부분을 담고 있습니다.
자세한 설명은 다음을 참조하세요. :link: [config.json](config)


## NetworkPerformance
MDC의 GPU 사용량을 저장하는 객체입니다.  
Controller가 일정시간마다 네트워크 성능 요청을 보낼 때, MDC가 해당 객체를 전송합니다.  

### Attributes
`gpu_capacity`: float
- GPU 사용량을 입력으로 받습니다.  
- GPU 사용량은 `spec/GPUUtilManager`가 현재 MDC가 사용한 GPU의 EMA입니다.
- 0.0 ~ 1.0 사이의 실수를 보장합니다.  

`ip`: str
- 해당 객체를 발행한 MDC의 IP입니다.  
- Controller는 각 객체마다 GPU 사용량을 추적하여 스케쥴링합니다.  


```
본 자료는 [해당 이론/개념]에 대한 전체적인 설명을 담고 있는 것이 아니라, 
핵심적인 사항들 혹은 일부 중요 개념들만을 간략하게 정리하고 있습니다. 
이는 주제의 개요를 제공하며, 각 항목에 대한 보다 상세한 정보나 추가적인 
설명은 해당 분야의 전문적인 자료나 참고 문헌을 통해 확인할 수 있습니다.
```

# 운영체제 기초

Instance, Progcess, Contxext
- Promgram이 실행된 상태로 여기서는 모두 동일한 개념으로 간주  

### PCB 메타데이터 구성
- PID : Process ID
- Files : Apllication이 읽고 쓰는 파일
- Code : CPU에서 실행되는 프로그램 명령
- Heap : Application에 필요한 데이터 저장
- MainThread : Stack, Instruction Pointer로 Thread별로 독립적으로 구성되며 기본적으로 1개존재하며 Thread추가 가능
  - Stack : 메모레이 저장되며 지역 변수 저장, 기능의 실행
  - Instruction Pointer : 실행명령어의 주소를 가리키는 역할

### Context Switch
- CPU의 Thread교체시 사용되는 비용

### Thrashing
- 병행성을 얻는데 사용된 Context Switch의 비용이 실제 생산작업관리보다 더 많이 사용된 경우

### Epoch
- 스레드가 생성된 시간이나 특정 작업을 시작한 시간 등으로 정의

### Dynamic Priority
- 스레드가 실행시간을 할당 받기 위한 우선순위로 Static Priority, Bonus로 구성
  - Static Proirity : 프로그래머가 정하는 우선순위
  - Bonus : 각각의 epoch마다 운영체제거 조절되며 음수도 될 수 있다.

### 멀티 스레드 아키텍처 vs 멀티 프로세스 아키텍처
- 프로세스 내의 Thread의 Context Switch < 서로다른 프로세스 간의 Thread의 Context Switch
- 하나의 Thread 마비시 모든 Thread마비
- ...
---

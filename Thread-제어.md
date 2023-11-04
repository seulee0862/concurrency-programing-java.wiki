## 스레드 제어시 필요 개념

본문에선 일반 스레드(non demon threads), 사용자 스레드 둘다 같은 의미로 취급한다.

### Demon Thread 특징
- 백그라운드에서 실행됩니다.
- 사용자 스레드 종료시 힘께 종료됩니다.
- Demon스레드의 설정은 Thread생성후 시작시점 전에 이루어져야합니다.

### Inturrupt 주의사항
- 중지가 아닌 신호일뿐이다 즉, Inturrupt요청을 어떻게 처리할지는 Thread에 정의되야한다
  - java e.g if(thread.isInterrupted) .. or try{}catch(InterruptedException e) {.. 정의} 

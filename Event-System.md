# Event Object
EventObject 클래스는 Unity에서 InteractableObject를 상속받아 특정 조건(충돌, 상호작용, 객체 생성)에 따라 이벤트 시퀀스를 트리거하는 기능을 제공합니다.
## 클래스 개요
### 필드
* isLoop (bool):
    * 이벤트 시퀀스를 무한 반복할지, 한 번만 실행할지를 결정하는 변수입니다.

* trigger (EventTrigger):
    * 이벤트 시퀀스를 언제 트리거할지 지정하는 열거형 변수입니다. 사용할 수 있는 옵션은 다음과 같습니다:
    * OnCollisionEnter: 다른 콜라이더가 이 객체의 콜라이더에 들어왔을 때 트리거합니다.
    * OnInteraction: 사용자와의 상호작용 시 트리거합니다.
    * OnAwake: 객체가 장면에 처음 생성될 때 트리거합니다.

* triggerLimitCounter (int):
    * 이벤트 시퀀스가 트리거될 수 있는 횟수를 제한합니다. -1 값은 제한이 없음을 의미합니다.

* eventSequence (List<Event>):
    * 트리거 조건이 충족되었을 때 실행될 Event 객체들의 리스트입니다.

## 이벤트 루프를 실행하는 코루틴에 대한 참조를 저장합니다.
### 메서드

* EventLoop()
    * eventSequence 리스트를 순회하며 각 Event 객체를 실행하는 코루틴입니다.
    * isLoop가 true인 경우 이 루프가 무한히 반복됩니다.

* TriggerEvent()
    * 이벤트 시퀀스를 실행하도록 EventLoop 코루틴을 시작합니다.
    * 이미 이벤트 루프가 실행 중인 경우, 현재 루프를 중지한 후 새로 시작합니다.

* KillEvent()
    * 현재 실행 중인 이벤트 루프 코루틴이 있다면 이를 중지합니다.
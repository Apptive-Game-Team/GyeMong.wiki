UI를 어떻게 관리하는 것이 좋을까 정리하면서 구현 중
### UI의 분류
- 생각한 이유 : RuneWindow 만들려고 보니까, 옵션창과 룬 창이 같이 뜨면 이상할 것 같고 이를 통제하는 무언가가 있어야 할 것 같음. 그래서 전체 화면 UI는 최대 1개까지 띄워주고 다른 창을 띄우려고 하면 전의 것을 덮거나 혹은 꺼버리거나 하는 식의 관리 필요.
- FullUI : 전체 스크린을 가리는, 혹은 이에 준하게 플레이 자체를 심하게 방해하는 크기의 UI
- PartialUI : 조그만 크기의, 화면을 조금 가리는 UI라 여러 개를 띄워줘도 되는 UI.
- UICursor : 현재 선택한 UI를 가리키는 커서 표시자.
- UI를 키보드로 조작하려면 현재 선택된 UI에 테두리로 빛나게 해주는 작업이 필요할듯
- 뭔가 Rune UI 나올 때 애니메이션이나 연출이 들어가면 좋을 것 같은데.. ex) 책이 촤르륵 / 도감 열기 / 종이를 연다던지... 스토리나 설정에 걸맞는 어떤 연출이 있으면 좋을 것 같음.
### Interface
- ISelectableUI : 선택 가능한 UI 기능. 상하좌우 키로 UI 이동 가능.
- ISelectableContainerUI : 선택 가능한 UI들을 포함하고 있는 UI. 여기서 선택 가능한 ui들의 리스트를 관리하고, 실제 입력을 받았을 때 현재 ui커서를 옮기는 등의 역할을 한다. 
- IDescriptionableUI : 설명이 있는 UI 기능. ui 커서가 있는 곳의 정보를 IDescriptionUI에 뿌려준다.
- IDescriptionUI : 설명충 UI 기능. 받은 정보를 display한다.
### Enum
- SelectableUIState : 선택가능 UI의 상태. 선택 불가 상태시 회색이 되고 선택이 안됨.
    - Activated : 선택 가능
    - Inactivated : 회색, 선택 불가

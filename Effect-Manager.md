# Effect Manager
* 기능
    * Hurt Effect, 카메라 진동 등의 이벤트를 쉽게 호출할 수 있도록 합니다.
* 사용 방법
    * Assets/Prefabs/EventManager.prefab를 Hierarchy에 올립니다.
    * Main Camera에 Assets/Scripts/Event/CameraController.cs를 적용시킵니다.
    * 필요시엔 EventManager->Canvas->RenderCamera에 Main Camera를 적용시킵니다.

    * 코드 내에서 EventManager.Instance를 통해 객체를 참조 합니다.

    * Methods
        * ## void HurtEffect(float amount)
            - 다쳤을 때 화면 효과를 표시합니다.
            - param 
                - float amount
                 0이면 아예 투명, 1이면 아예 불투명하도록 HurtEffect의 투명도를 변화시킵니다.
            ```
                EventManager.Instance.HurtEffect(0.1f);
            ```
        * ## void ShakeCamera()
            - 카메라의 진동을 발생 시킵니다. 0.5초 동안 진동합니다.
            ```
                EventManager.Instance.ShakeCamera();
            ```
        * ## void FadeIn()
            - 화면이 점점 밝아집니다. FadeOut()후에 사용해야 변화가 있습니다.
            ```
                EventManager.Instance.FadeIn();
            ```
        * ## void FadeOut()
            - 화면이 점점 어두워져서 결국 검은 화면이 됩니다. 이후 FadeIn()을 통해 원상복구 시킬 수 있습니다.
            ```
                EventManager.Instance.FadeOut();
            ```
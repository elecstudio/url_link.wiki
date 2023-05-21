Adobe XD UI를 Android Studio로 쉽게 추출하는 방법

[원본 출처] https://www.geeksforgeeks.org
https://www.geeksforgeeks.org/how-to-extract-adobe-xd-ui-to-android-studio-easily/

***

Adobe XD 는 강력하고 협업적인 UI/UX 프로토타이핑 및 앱 디자인입니다. 이러한 프로토타입은 개발자가 실행 방법에 대한 명확한 계획을 갖기 위해 인터페이스의 실제 코딩을 시작하기 전에 필연적으로 개발됩니다. 또한 현재 베타 버전으로 제공되는 공동 편집 기능을 통해 디자이너는 실시간으로 함께 프로젝트에서 팀으로 작업할 수 있습니다. 마찬가지로 Android Studio 는 Android 앱 개발을 위한 공식 IDE(통합 개발 환경) 이며 JetBrains의 IntelliJ IDEA 소프트웨어 를 기반으로 합니다 . 이 기사에서는 Adobe XD에서 디자인된 UI를 Android Studio로 쉽게 추출하는 방법을 살펴봅니다.

단계별 구현
1단계: 먼저 아래와 같이 Adobe XD에서 앱의 UI 디자인을 만들어야 합니다.



2단계: 이제 추출하려는 UI를 선택하고 Ctrl + E를 누르고 Android를 선택합니다. 내보낼 폴더를 선택하고 내보내기를 누르십시오.



Android로 UI 추출

3단계: 이제 "Assets" 폴더를 열면 UI가 다른 크기(예: hdpi, ldpi, mdpi 등)의 다른 폴더에 저장되어 있는 것을 볼 수 있습니다.


자산 폴더

4단계: 이제 Android Studio를 열고 화면 왼쪽에 있는 Resource Manager로 이동합니다.


Android Studio의 리소스 관리자

5단계:  이제 이전에 저장한 자산 폴더를 열고 폴더의 모든 항목을 선택한 다음 리소스 관리자로 "끌어다 놓기"를 수행합니다.


드래그 앤 드롭하면 다음 과 같이 표시됩니다.

6단계: 다음 > 가져오기를  클릭합니다 . 이제 모든 파일을 올바르게 가져왔는지 확인하려면 XML 파일로 이동하고 파일을 배경 이미지로 넣어 테스트합니다.


여기서 텍스트 보기 ' 배경은 @drawable/welcome_back으로 설정됩니다.


결과 출력

7단계:  drawable 폴더를 확인하여 UI가 올바르게 추출되었는지 확인할 수도 있습니다.


Drawable 폴더에서 UI 확인

최종 업데이트: 2023년 1월 25일
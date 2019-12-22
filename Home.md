# How to..

## Run
\*Ubuntu 18.04*
1. 파일들을 로컬 저장소의 한 폴더 내에 내려받습니다.
2. 터미널을 실행시킵니다.
3. 로컬 저장소에 접근한 후 다음 명령어를 입력합니다.
```
javac Main.java
java Main
```

## Enjoy

 화면 구성은 다음과 같습니다.<br>
![rr](https://user-images.githubusercontent.com/55306894/71316251-0da54380-24b0-11ea-94ba-25bf240e0063.png)

<br>① 캔버스
1. 캔버스는 그림을 그릴 공간입니다.
2. 사용법은 다음과 같습니다.<br>
<br>&nbsp; · 그림 그리기
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MODE: PENCIL (Default) - 캔버스 위에서 마우스 왼쪽 버튼을 누르고 있으면 잉크가 나옵니다.
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MODE: ERASER - 캔버스 위에서 마우스 왼쪽 버튼을 누르고 있으면 지우개에 힘을 주어 지웁니다.
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MODE: BUCKET - 픽셀 하나를 마우스 왼쪽 클릭하면 잉크를 떨어뜨리고, 그 픽셀로부터 잉크가 번져나갑니다.
<br><br>&nbsp; · 색 변경
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 픽셀 하나를 오른쪽 버튼으로 누르면, 현재 물감색을 그 픽셀에 칠해져 있는 색으로 변경합니다.

<br>② 팔레트
1. 팔레트를 이용해서 물감색을 간편하게 변경할 수 있습니다.<br>
<br>&nbsp; · 색 변경
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 팔레트의 물감을 마우스로 누르면, 현재 물감색을 그 물감의 색으로 변경합니다. (스포이드)

<br>③ 물감색
1. 현재 물감색에 대한 정보가 표시됩니다.
2. 이 버튼을 왼쪽 클릭하면, 물감색을 다양하게 변경할 수 있습니다. (Swatches, HSV, HSL, RGB, CMYK)


<br>④ 지우개
1. 지우개로 이미 칠해진 픽셀의 색을 지울 수 있습니다.
<br>&nbsp; · 모드 변경
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 현재 모드가 지우개가 아닐 경우, 모드를 지우개로 바꿉니다.
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 현재 모드가 지우개일 경우, 모드를 연필로 바꿉니다.


<br>⑤ 페인트통
1. 닫힌 영역에 페인트통을 부으면, 잉크가 해당 영역의 경계까지 퍼져나갑니다.
<br>&nbsp; · 모드 변경
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 현재 모드가 페인트통이 아닐 경우, 모드를 페인트통으로 바꿉니다.
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 현재 모드가 페인트통일 경우, 모드를 연필로 바꿉니다.


<br>⑥ 클리어 
1. 그린 그림이 마음에 들지 않으면, 새 도화지를 받을 수 있습니다.
<br>&nbsp; · 초기화
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 버튼을 누르면, 모든 픽셀의 색이 초기화됩니다.

<br>⑦ 상태창
1. 현재 모드, 마우스 위치, 마우스 왼쪽이 눌린 상태인지 알려줍니다.

<br>○ 툴바
1. File
<br>&nbsp; · 그림을 저장하고, 불러올 수 있습니다.

## Learn
&nbsp;&nbsp;GUI와 객체 지향 프로그래밍을 처음 접하시는 분들께는 소스 코드를 분석해보는 것도 추천합니다.<br>
&nbsp;&nbsp;공부하다가 궁금한 것이 생기면 다음 이메일로 연락 바랍니다. high092@naver.com
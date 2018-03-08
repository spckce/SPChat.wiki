https://codelabs.developers.google.com/codelabs/webrtc-web/#7 의 코드 분석 내용임.
# 시나리오
user A 가 방 만듦 -> user B 가 방에 접속함 -> webRTC 하기위한 handshake
# 대충요약
getUsetMedia() 로 각자 카메라에서 정보 얻어온다

통신을 하기 위해 A가 RTCConnection을 만들고 자기의 세션정보를 바탕으로 offer 를 B에게 보낸다

B는 그걸 받아서 RTCConnection 정보 설정하고 자기의 세션정보를 넣어서 answer 를 A에게 보낸다

A는 answer를 받아서 B의 정보 설정을 완료한다 (handshake 끝)

이후에 실제 통신을 어떻게 할지 프로토콜 (UDP/TCP 둘다 사용가능하기때문에 정보가 둘다 가는것같음) 정보 교환한다 ICE 라는 framework 가 그런 잡다한일을 해준다
# 보는법
A: 검은색글씨-왼쪽 B: 녹색글씨-왼쪽 서버: 검은색글씨-오른쪽
![](https://github.com/spckce/SPChat/blob/master/IMG_3082.JPG)
![](https://github.com/spckce/SPChat/blob/master/IMG_3083.JPG)
![](https://github.com/spckce/SPChat/blob/master/IMG_3084.JPG)
# Q&A 자주 물어보는 질문들

### Q. nginx.exe가 실행되지 않는 경우는 어떤 경우가 있나요?  
A. 현재까지 확인된 nginx가 제대로 실행되지 않는 경우는 크게 다음과 같습니다  
(1) 유효하지 않은 twitch/youtbe 키 값 및 추가적인 rtmp 서버/키 값이 입력된 경우  
(2) Windows Defender 외의 서드파티 백신을 사용 할 경우
  
### Q. nginx.exe가 실행중인지 확인하는 방법이 있나요?  
A. '도구' > 'NGINX 프로세스 확인' 탭을 클릭하면 됩니다  
![확인1](https://user-images.githubusercontent.com/38521736/113497803-3b49bb00-9542-11eb-894a-15d47f5536e3.png)  
![확인2](https://user-images.githubusercontent.com/38521736/113497806-3f75d880-9542-11eb-856b-bd39714937fb.png)
  
### Q. 녹화 기능은 뭔가요?
A. nginx RTMP 모듈의 포함된 기능인 record를 사용한 기능입니다, 해당 기능은 nginx.exe를 통한 스트리밍 영상을 자동으로 자신의 컴퓨터에 기록해 줍니다
  
### Q. 아프리카TV 플랫폼에서 송출이 되지 않습니다
A. 아프리카TV는 nginx.exe를 통한 스트리밍을 막고 있습니다

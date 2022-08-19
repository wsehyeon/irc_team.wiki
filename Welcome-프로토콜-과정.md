## Welcome 프로토콜 흐름  
<img src="https://github.com/42swang/ft_irc_team/blob/master/welcome.png" width="750" height="1000"/>


## irssi 주의점

### `/connect <ip> <port> <pass>` 로 연결을 시도할 때 주의점  
- irssi는 /connect 명령어를 사용할 때마다 새로운 fd로 연결을 시도한다.  
- irssi는 `PASS`와 `USER` 명령어를 지원하지 않음  
  - `PASS` → unknown command  
  - `USER` → USERHOST로 자동 변환  


### 서버와 연결이 실패하여 클라이언트를 제거해야 하는 경우
1. `irssi 에서 비밀번호를 입력하지 않았을 때`
2. `irssi 에서 비밀번호를 틀리게 입력했을 때`

- 두가지 경우 /connect 명령어를 사용해서 접속을 다시 시도해야하므로 클라이언트를 지워야함.
- 연결을 잘 끊어주면 fd 재사용가능
    
    ```cpp
    *Accept Client fd: 4*
    ---- recvMsgBuf --- 
    CAP LS
    PASS 0004
    NICK swang
    USER swang swang 127.0.0.1 :swang
    
    pollfd : 4
    ㄴ--- endRecvMsgBuf ---
    

    *Accept Client fd: 4*
    ---- recvMsgBuf --- 
    CAP LS
    PASS 0005
    NICK swang
    USER swang swang 127.0.0.1 :swang
    
    pollfd : 4
    ㄴ--- endRecvMsgBuf ---
    

    *Accept Client fd: 4*
    ---- recvMsgBuf --- 
    CAP LS
    PASS 0006
    NICK swang
    USER swang swang 127.0.0.1 :swang
    
    pollfd : 4
    ㄴ--- endRecvMsgBuf ---
    ```
    
    -> 연결실패시 fd를 잘 닫아주면 새로 접속하더라도 클라이언트 fd가 4번에 계속 재할당 됨.

<br> 

## nc 주의점

### PASS, NICK, USER 명령어를 순서대로 입력하지 않을 때

`PASS 처리 전` → 클라이언트 delete, 소켓 close

`PASS 처리 후` → NICK 명령어를 기다리는 단계, NICK이 제대로 처리 될 때까지 다른 명령어 사용불가

`PASS, NICK 처리 후` → USER 명령어를 기다리는 단계, USER 정보가 제대로 처리 될 때까지 NICK 제외 다른 명령어 사용 불가

`PASS, NICK, USER 모두 완료` → welcome 응답

welcome 응답이 전해진 후 들어오는 USER, PASS는 이미 등록되었다는 숫자 응답을 전달하고 NICK은 nickname 등록이 아닌 `변경`의 의미로 사용됨

<br>

## irssi, nc 공통 사항
- welcome 프로토콜이 완료되기 전까지는 명령어 입력 불가능
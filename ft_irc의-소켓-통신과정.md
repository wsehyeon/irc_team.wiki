## 서버소켓 플로우차트
![ft_irc 소켓통신](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1e4ce0af-57b5-4b6c-adf4-82d3d48669e9/ft_irc-socket.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220723%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220723T070718Z&X-Amz-Expires=86400&X-Amz-Signature=b91f75131694c23c4dcc72cbd33bca23326dc3044a9856b3651eee36a444c9bd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22ft_irc-socket.png%22&x-id=GetObject)

# 1. 서버 소켓 생성

- socket() 함수를 사용하여 소켓을 생성한다.
- 소켓 생성시 옵션을 통해 어떤 프로토콜을 사용해서 통신을 할 지 결정한다.

### 헤더에 정의된 소켓 구조체

```cpp
sockaddr_in _serverSocketAddr;
sockaddr_in _clientAddr;
```

### **프로토콜 체계 (Protocol Family)**

```cpp
_serverSocketFd = socket(PF_INET, SOCK_STREAM, IPPROTO_TCP);
```

- PF_INET : 프로토콜 패밀리 중 IPv4 인터넷 프로토콜을 사용하겠다.
- SOCK_STREAM : TCP 방식의 스트림 전송방식을 사용하겠다.
    
    (UDP는 데이터 그램 형식을 사용)
    
- IPPROTO_TCP : TCP 프로토콜을 사용하겠음
    
    +) 0을 넣어도 자동으로 인식함

### **주소 체계(Address Family)**

```cpp
_serverSocketAddr.sin_family = AF_INET;
_serverSocketAddr.sin_addr.s_addr = htonl(INADDR_ANY);
_serverSocketAddr.sin_port = htons(_port);
```

- 주소 체계를 AF_INET로 설정
    - 소켓 구조체가 `sockaddr_in` 인 이유
        
        : sockaddr 구조체를 그대로 사용할 경우, IP주소와 port번호가 조합되어 있어 데이터를 사용하기에 불편함.
        
    - `sockaddr_in` 구조체에서는 IPv4 주소체계를 사용한다.
- `INADDR_ANY` : 컴퓨터 내의 ip주소를 자동으로 할당. 컴퓨터 내에 2개의 ip를 할당 받아서 사용하는 경우 포트번호만 일치하면 데이터를 수신할 수 있음. 서버의 구현에서 선호되는 방식
- htonl : host byte인 4바이트 정수를 tcp/ip 네트워크에서 사용되는 network byte인 32비트 정수로 바꿔준다
- htons : 역시 host byte 2바이트 정수를 network byte로 바꿔줌

# 2. 소켓에 주소를 할당하기

- bind() 함수를 사용하여 소켓에 주소를 할당한다.

```cpp
	if (bind(_serverSocketFd, (const sockaddr *)&_serverSocketAddr, sizeof(_serverSocketAddr)))
```

- 우리의 서버 소켓구조체는 sockaddr_in 구조체라서 socketaddr로 변환해준다.
- ip 주소 + 포트번호를 소켓과 결합시킴

# 3. 서버 소켓을 대기상태로 만들기

: 해당소켓에 연결 요청이 올 때까지 대기하도록 listen 함수를 사용

```cpp
if (listen(_serverSocketFd, 15) == -1)
```

- listen 함수가 호출 된 이후부터 클라이언트에서 연결이 가능
- 두번째 인자는 연결요청 대기열의 크기

### 연결요청과 연결요청 대기열

- 연결요청 대기상태
    - 대기열(큐)와 서버 소켓이 완전히 준비되어 클라이언트의 연결 요청을 받아들일 수 있는 상태
    - listen() 함수 호출에 성공하면 서버소켓에 오는 연결 요청은 대기열로 들어가 순서대로 연결 요청이 수락될 때 까지 기다려야함.
    - listen() 함수 호출 성공 시 서버 소켓 상태가 listen 상태로 변경된다.


# 4. 연결요청을 수락하기

: 연결 요청이 오면 accept 함수를 통해 연결을 수락하여 새로운 fd를 할당 받을 수 있다.

```cpp
_clientFd = accept(_serverSocketFd, (struct sockaddr *)&_clientAddr, &_clientLen);
```

- 역시 socket 구조체가 다르기 때문에 형변환 해줌
- 새로운 소켓 디스크립터를 반환 받아 이 fd를 통해 데이터를 송수신 함.

# 5. 데이터 송수신

: recv(), send()를 통해 데이터를 주고 받는다

```cpp
if (recv(_pollClient[i].fd, buf, 512, 0) <= 0)

send(it->first, str.c_str(), str.length(), 0);
```

- send 와 recv는 마지막 인자로 옵션을 받을 수 있음. 여기선 사용하지 않았음

# 6. 연결 종료

: close 함수를 이용하여 소켓 디스크립터를 닫는다.
```cpp
// 서버 클래스 소멸자에 구현된 클라이언트fd를 close
std::map<int, Client *>::iterator it = _clientList.begin();
for(; it != _clientList.end(); it++)
		close((*it)->first);

// quit에 구현된 close
close(client->getClientFd());

// server.execute에 구현된 서버소켓 close
close(_serverSocketFd);
```
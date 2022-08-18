Welcome to the ft_irc_team wiki!

## IRC
- Internet Relay chat, 실시간 인터넷 채팅 프로토콜의 시초


## ip:port 통신

- 특정 pc의 주소인 ip와 특정한 통로를 나타내는 port를 이용하여 ft_irc 서버에 접속할 수 있다.
- 발신 컴퓨터에서 출발한 패킷은 tcp/ip 계층을 거치며 전송계층에서 포트번호(논리적 주소)를 통해 응용프로그램을 구분한다.
- nc 테스트는 127.0.0.1 ip를 사용하는데, 이 ip주소는 자기 자신(localhost)을 가리키는 ip이다.
- 이미 사용중인 port 번호는 중복해서 사용할 수 없다. (bind 에러)


## 소켓
- 떨어져 있는 두 호스트를 연결해주는 데이터 통로
- 인터페이스 역할을 하는 구조체로 데이터를 주고 받을 수 있다.
- 소켓의 역할에 따라 서버 소켓, 클라이언트 소켓으로 구분된다.
- [ft_irc의 소켓 통신과정](https://github.com/42swang/ft_irc_team/wiki/ft_irc%EC%9D%98-%EC%86%8C%EC%BC%93-%ED%86%B5%EC%8B%A0%EA%B3%BC%EC%A0%95)
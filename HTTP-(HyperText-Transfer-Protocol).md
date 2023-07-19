# HTTP

> [HTTP(HyperText Transfer Protocol)](https://www3.ntu.edu.sg/home/ehchua/programming/webprogramming/HTTP_Basics.html) 정리

## Basics

### Introduction
#### The WEB
- 인터넷(또는 web) : 대규모 분산 클라이언트/서버 정보 시스템
![](https://www3.ntu.edu.sg/home/ehchua/programming/webprogramming/images/TheWeb.png)
- Web위에서 많은 앱들(ex. web 검색, 이메일, 파일 전송, 오디오&비디오 스트리밍 등)이 concurrent하게 동작함. <br> 클라이언트와 서버 사이의 적잘한 소통을 위해, 앱들은 application-level 프로토콜(ex. HTTP, FTP, SMTP, POP)을 지켜야 함.

#### HyperText Transfer Protocol (HTTP)
- ** HTTP(HyperText Transfer Protocol) ** : 인터넷에서 가장 유명한 프로토콜
  - HTTP특징
     - 비대칭적인 요청-응답 클라이언트-서버 프로토콜 
      1) HTTP 클라이언트는 요청 메시지를 HTTP 서버에 보냄.
      2) 서버는 이에 대해 응답 메시지를 반환. 
      > 즉, HTTP는 풀 프로토콜로서 클라이언트가 서버로부터 정보를 가져오는(pull) 방식을 사용.<br> 서버가 정보를 클라이언트로 보내주는(push) 것이 아닌 클라이언트가 정보를 서버에서 가져오는 방식.
![](https://www3.ntu.edu.sg/home/ehchua/programming/webprogramming/images/HTTP.png)
     - 무상태(stateless) 프로토콜
       - 현재 요청을 처리하는데 이전 요청을 사용하지 않음.
     - H데이터 타입과 표현(representation)을 파악하여 전송되는 데이터에 독립적으로 시스템을 구축할 수 있도록 허용
     - REC2616 인용
       > Hypertext Transfer Protocol (HTTP)가 분산형, 협업형, 하이퍼미디어 정보 시스템을 위한 application-level 프로토콜이다. HTTP는 제네릭하고 상태를 유지하지 않는(stateless) 프로토콜로, 하이퍼텍스트를 위한 사용 이외에도 이름 서버 및 분산 객체 관리 시스템과 같은 다양한 작업에 사용될 수 있으며, 요청 메서드, 오류 코드 및 헤더의 확장을 통해 기능을 확장할 수 있다.

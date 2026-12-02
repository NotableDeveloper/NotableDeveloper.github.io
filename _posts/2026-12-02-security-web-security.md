---
title: "8. 웹 보안"
title_order: 8
description: "웹 보안에 관한 네트워크 보안 이론."
date: 2026-12-02 23:34:38 +0900
categories: [Network Security, Theory]
tags: [network-security]
---

## 1. 개요

![웹 보안 — 1. 개요 그림 1](/assets/images/network-security/theory/08-figure-01.png)

위 그림은 웹 브라우저(클라이언트)와 웹 서버 간의 구조이다. 웹 브라우저에서 요청을 보내면 방화벽을 거쳐 웹 서버의 웹 어플리케이션은 데이터베이스에서 데이터를 가공하여 서비스를 제공한다.  이러한 구조에서 네트워크 보안을 위협할 수 있는 행동들은 다음과 같다.

![웹 보안 — 1. 개요 그림 2](/assets/images/network-security/theory/08-figure-02.png)

## 2. 전송 계층의 보안

전송 계층에서의 보안 서비스는 대표적으로 TLS(Transport Layer Security)가 있다. TLS는 SSL(Secure Sockets Layer)의 진화된 버전이기도 하다.

TLS는 두 계층의 프로토콜로 구성된다.

![웹 보안 — 2. 전송 계층의 보안 그림 3](/assets/images/network-security/theory/08-figure-03.png)

가장 최상위에 있는 프로토콜은 상호 인증 및 키 교환을 담당하고, 그 아래에 위치한 프로토콜은 MAC, 암호화를 담당한다.

- TLS 개념
    - TLS Session
        - 하나의 클라이언트와 하나의 서버 association
        - 세션의 시작은 Handshake 프로토콜을 사용한다.
        - 세션 시에 암호적 보안 매개변수를 정의한다.
        - 매 연결 시에 보안매개변수 협상을 새로 하지 않기 위해 세션을 사용한다.
        - 여러 개의 연결을 포함할 수 있다.
    
    - TLS Connection (암호화 단위)
        - 암호 키의 사용 단위이다.
        - peer - peer 관계이다.
        - 일시적이다
        - 한 개의 세션에 속한다.

- 세션 상태(Session state) 매개 변수
    - 세션 식별자 (Session identifier)
        
        활동 상태나 재시작할 수 있는, 현재의 세션 상태를 나타내기 위해 서버가 선택하는 임의의 바이트 열을 말한다.
        
    - 대등 인증서 (Peer Certificate)
    대등의 X509.v3 인증서를 말한다. 이 요소의 상태는 비어(= null) 있을 수도 있다.
        
        
    - 압축 방법 (Compression method)
    암호화 전 압축에 사용하는 알고리즘을 나타낸다.
    - 암호 명세 (Cipher spec):
        
        MAC 계산에 사용되는 용량이 큰 데이터에 대한 암호 알고리즘(null, DES 등)과 해시 알
        고리즘(MD5 나 SHA-1 등)을 나타낸다. 
        
        또, hash_size 같은 암호적 속성도 정의한다.
        
    
    - 마스터 비밀 (Master secret)
    클라이언트와 서버가 공유하는 48-바이트 비밀 데이터를 말한다.
    
    - 재시작 여부 (Is resumable)
    새 연결을 시작하기 위해서 세션을 사용할 수 있는지 아닌 지를 나타내는 플래그 변수이다.

- 연결 상태(Connection state) 매개 변수
    - 서버와 클라이언트 랜덤(server and client random)
    - 서버 기록 MAC 비밀(Server write MAC secret)
    - 클라이언트 기록 MAC 비밀(Client write MAC secret)
    - 서버 기록 키(Server write key)
    - 클라이언트 기록 키(Client write key)
    - 초기화 벡터(Initialization vectors)
    - 순서 번호(Sequence numbers)

이러한 개념에 따라 TLS 레코드 프로토콜은 다음과 같이 동작한다.

![웹 보안 — 2. 전송 계층의 보안 그림 4](/assets/images/network-security/theory/08-figure-04.png)

하나씩 살펴보면 다음과 같다.

- 단편화 : 2^14 Byte보다 작거나 같은 크기의 블록으로 단편화한다.

- 압축 : 알고리즘을 자유롭게 선택하여 1024 Byte 이하로 압축한다.

- MAC 계산 : 다음과 같이 각 데이터들을 Concat 연산하여 Hash 함수로 계산한다.
    
    ```
    HMAC_Hash(MAC_write_secret,seq_num∥TLSCompressed.type∥TLSCompresse d.version∥
    TLSCompressed.length∥TLSCompres sed.fragment)
    ```
    

- 암호화 : 압축된 메시지와 MAC을 대칭 암호로 암호화한다. 암호화 시에 내용의 길이가 절대 1024 Byte로 늘어나서는 안 된다. 즉, 암호화까지 해서 만들어낸 데이터의 총 길이가 2^14 + 2048 Byte를 초과하지 않도록 한다.

TLS의 최상위 프로토콜은 다음과 같은 역할을 담당한다.

- 암호명세 변경 : 세 가지 SSL 지정 프로토콜 중에 가장 간단한 바이트로 구성되어 연결에 사용할 암호 도구(Ciper suites)를 갱신한다.

- 경고 프로토콜 : 대등 개체에서 SSL 관련한 경고를 준다. 각 메시지는 2Byte로 구성되며, 첫 번째 바이트는 메시지 엄밀성 전달을 위해 다음과 같은 두 가지 값을 갖는다.
    - 경고(Warning)
    - 심각(fatal, 즉시 연결을 단절)
    
    또, 두 번째 바이트는 특정 경고를 나타내는 코드를 포함한다. 
    

- Handshake 프로토콜 : 서버와 클라이언트 간의 상호 인증을 담당한다. 암호, MAC 알고리즘, SSL 레코드 안 데이터를 보호하는데 사용할 암호키(Master secret)를 협상한다.
    
    ![웹 보안 — 2. 전송 계층의 보안 그림 5](/assets/images/network-security/theory/08-figure-05.png)
    
    Handshake는 다음과 같은 네 가지 단계로 구성된다.
    
    1. 보안 기능 설정
    2. 서버 인증과 키 교환
    3. 클라이언트 인증과 키 교환
    4. 종료
    
    이를 도식화하면 다음과 같다.
    
    ![웹 보안 — 2. 전송 계층의 보안 그림 6](/assets/images/network-security/theory/08-figure-06.png)
    
    첫 번째 단계에서는 앞서 살펴 본 매개변수들을 주고 받으며 세션 연결을 준비한다. 특히, 서버와 클라이언트 간의 버전을 맞춰보는 단계이다. (버전이 맞지 않으면 세션 연결을 허용하지 않는다.)
    
    두 번째 단계에서는 서버가 필요에 따라 인증서 요구하고, hello 요청을 끝낸다.
    
    ![웹 보안 — 2. 전송 계층의 보안 그림 7](/assets/images/network-security/theory/08-figure-07.png)
    
    세 번째 단계에서도 요청에 따라 인증서를 보내고, 서버에 키 교환을 보낸다.
    
    네 번째 단계에서는 암호 조합을 교환하고 프로토콜을 종료한다.
    
    이 과정을 거치면 서버와 클라이언트는 서로 pre master secret를 교환하게 된 것이다. 이는 RSA 혹은 DH를 이용하여 교환한 것이며, pre master secret를 통해 master secret를 유도할 수 있다.
    
    ```
    master_secret = PRF(pre_master_secret, "master secret",
    							ClientHello.random || ServerHello.random)
    ```
    
    이 때 등장하는 PRF(Pseudo Random Function)는 다음과 같이 키를 확장하고, 난수를 사용하여 긴 데이터 블록을 생성하는 함수이다.
    
    ```
    PRF(secret, label, seed) = P_<hash> (secret, label∥seed))
    ```
    
    ![웹 보안 — 2. 전송 계층의 보안 그림 8](/assets/images/network-security/theory/08-figure-08.png)
    

- 연결 계층 매개변수
    
    하나의 연결이 이뤄지면, 마스터 시크릿으로부터 다음과 같은 암호 매개변수가 생성된다.
    
    - Client write MAC secret
    - Server write MAC secret
    - Client write key
    - Server write key
    - Client write IV
    - Server write IV

- 하트비트(Heartbeat) 프로토콜
    
    정상적으로 동작하는 것을 나타내기 위해 혹은 시스템의 다른 부분과 동기화를 하기 위해 하드웨어나 소프트웨어가 생성하는 주기적인 신호를 주고 받는 것을 말한다. (= 가용성 모니터링을 위한 프로토콜이다.)
    

## HTTPS

HTTPS란 HTTP에 SSL를 overlab한 프로토콜이다. 웹 브라우저와 웹 서버 간의 안전한 통신을 구현하였으며, 모든 웹 브라우저에 내장되어 있다. 다음과 같은 특징이 있다.

- URL 주소가 https:// 로 시작한다.
- HTTP는 80번 포트를 사용하고, HTTPS는 443번 포트를 사용하여 SSL을 호출한다.

HTTPS에서 암호화하는 요소는 다음과 같다.

- 요청 문서 URL
- 문서 내용
- (브라우저 사용자가 입력한) 브라우저 양식 내용
- 브라우저가 서버에게 보낸 쿠키와 서버가 브라우저
로 보낸 쿠키
- HTTP 헤더 내용

연결을 시작할 때, HTTP 클라이언트는 다음과 같이 행동한다.

1. 적절한 포트(443번 포트)를 사용하여 서버에 연결을 시도한다.
2. TLS Handshake를 시작하기 위해 TLS ClientHello를 전송한다.
3. TLS Handshake가 마무리되면 첫 번째 HTTP 요청을 전송한다.
4. 모든 HTTP 데이터는 TLS 응용 데이터로 전송이 된다.

연결이 종료되면 HTTP 클라이언트나 서버는 다음과 같이 행동한다.

- HTTP 클라이언트 혹은 서버
    
    HTTP 레코드 안에 “Connection: Close”를 삽입하여 연결을 종료한다.
    
- TLS가 원격 TLS와 연결을 종료하는 경우
    
    TLS 경보 프로토콜인 Close_notify를 전송하고, 하위 TCP 연결을 종료한다.
    

또, TLS는 종료를 하는 과정에서도 상대에게 종료 경보를 보낸 뒤에, 상대방이 마찬가지로 종료 경보를 보내야 상호 간에 안전하게 종료되는 것인데, <u>상대방에게 종료 경보를 보내고 답장으로 종료 경보를 받지 않은 채로 종료하게 되면</u> 이는 **불안전 종료**를 한 것이 된다.

이는 서버 프로그램의 오류 혹은 TCP 연결 중단을 일으키는 통신 오류(= 혹은 공격으로 판단할 수도 있는)가 발생한 것이라 생각할 수 있다.

## 안전한 쉘(Secure Shell)

저비용으로 설계된 안전한 네트워크 통신용 프로토콜이다. 보다 일반적인 클라이언트, 서버 기능을 제공하며 파일 전송 및 전자메일 기능을 제공한다.

SSH 프로토콜 스택은 다음과 같다.

![웹 보안 — 안전한 쉘(Secure Shell) 그림 9](/assets/images/network-security/theory/08-figure-09.png)

- SSH 전송층 프로토콜
    
    Forward Secrecy을 만족하는 서버인증, 데이터 기밀성과 데이터 무결성을 제공하며, 전송 계층에서 옵션으로 압축 기능을 이용할 수 있다.
    
    또, 서버 인증을 위해 사용하는 것이 호스트키이다. 하나의 서버는 여러 개의 호스트키를 가질 수 있고, 여러 호스트는 동일한 호스트키를 공유할 수도 있다. 
    
    클라이언트는 서버의 호스트 공개키를 사전에 소유하고 있다가 서버에 대한 인증이 필요할 때 공개키를 보내고, 서버는 그에 대한 서명을 하여 서버를 검증하게 된다.
    
    - 호스트키 신뢰 방식
        - 신뢰 모델 1 : 클라이언트가 관리하는 호스트 공개키 로컬 데이터 베이스
            - 장점 : 중앙집중식 기반구조나 제 3의 조정 기관이 필요하지 않다.
            - 단점 : Name-value 쌍의 데이터 베이스를 관리해야 한다.
            
            Putty가 이와 같은 모델을 사용한다.
            
        
        - 신뢰 모델 2 : 클라이언트는 오직 CA 공개키만을 알고 있으며, CA가 인증한 모든 호스트키를 검증 가능하다.
            - 장점 : 관리 문제를 완화할 수 있다. 이상적으로 클라이언트는 오직 하나의 CA 키만 안전하게 저장하면 되기 때문이다.
            - 단점 : 각 호스트키는 인가 이전에 미리 CA에서 인증서를 받아놔야 한다.
            
            PKI가 이와 같은 모델을 사용한다.
            
        
    
    전송 계층에서는 다음과 같이 연결 설정 및 키 교환이 이루어진다.
    
    ![웹 보안 — 안전한 쉘(Secure Shell) 그림 10](/assets/images/network-security/theory/08-figure-10.png)
    
- SSH 사용자 인증 프로토콜
    
    SSH는 사용자 인증으로 다음과 같은 메시지와 인증 방법들을 사용한다.
    
    ![웹 보안 — 안전한 쉘(Secure Shell) 그림 11](/assets/images/network-security/theory/08-figure-11.png)
    

- SSH 연결 프로토콜
    
    논리적인 다중 채널을 형성하기 위한 프로토콜이다. 다음과 같은 단계를 갖는다.
    
    1. 채널 오픈
    2. 데이터 전송
    3. 채널 종료
    
    이를 도식화하면 다음과 같다.
    
    ![웹 보안 — 안전한 쉘(Secure Shell) 그림 12](/assets/images/network-security/theory/08-figure-12.png)
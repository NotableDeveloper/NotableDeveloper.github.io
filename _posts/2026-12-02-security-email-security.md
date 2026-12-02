---
title: "9. 이메일 보안"
title_order: 9
description: "이메일 보안에 관한 네트워크 보안 이론."
date: 2026-12-02 23:34:38 +0900
categories: [Network Security, Theory]
tags: [network-security]
---

## 1. 이메일 구조 및 형식

다음은 RFC 5598(Internet Mail Architecture) 개념 구조이다. 실제 구현을 나타낸 구조는 아니고, 이메일을 위해 개념적으로 필요한 요소들을 구조화한 것이다. 

![이메일 보안 — 1. 이메일 구조 및 형식 그림 1](/assets/images/network-security/theory/09-figure-01.png)

메일을 전송할 때에는 SMTP을 사용하고, 수신할 때에는 IMAP, POP을 주로 사용하는 것을 볼 수 있다. 각 프로토콜에 대해 살펴보면 다음과 같다.

- SMTP (Simple Mail Transfer Protocol)
    
    발신지에서 목적지까지 인터넷을 통해 메시지를 이동하는 데에 사용하는 프로토콜이다.
    
    MSA → MTA → … → MTA → MDA 순으로 메일이 전송되도록 한다.
    
    클라이언트가 서버에 TCP 접속을 하게 되면 시작되는 프로토콜이며, 클라이언트에서 서버 간의 명령과 서버에서 클라이언트 간의 명령 구조가 서로 다르다.
    
    - Client → Server 명령
        
        오직 한 줄의 텍스트로 구성되며, 네 글자의 명령어 이름과 매개 인자로 구성된다.
        
    - Server → Client 명령 (Reply, 클라이언트에 대한 답장)
        
        한 줄 이상의 텍스트로 구성되며, 세 자리 수의 코드와 추가적인 정보로 구성된다.
        
    
    예시는 다음과 같다.
    
    ![이메일 보안 — 1. 이메일 구조 및 형식 그림 2](/assets/images/network-security/theory/09-figure-02.png)
    
    Server가 foo.com, Client가 bar.com인 상황에서 서로 명령을 주고 받는 모습.
    

- POP3
    
    TCP를 통해 서버의 110번 포트에 연결되어 사용한다. 사용자 이름과 패스워드를 입력하여 허가가 나면 UA는 메일을 검색하거나 삭제하기 위해 다음과 같은 명령어들을 사용한다.
    
    ![이메일 보안 — 1. 이메일 구조 및 형식 그림 3](/assets/images/network-security/theory/09-figure-03.png)
    

- IMAP
    
    TCP 포트 143번을 이용하여 연결된다. POP3보다 인증이 강화된 (ID/PW를 사용하는 것이 아닌, 인증서를 사용하는) 프로토콜이기도 하다. POP3에서 제공하지 않는 추가적인 기능들도 제공한다. 예를 들면, 다음과 같은 것들이다.
    
    - 메시지를 읽음으로 표시 (POP3는 단순 가져오는 기능만 있다.)
    - 전자 메일이 오면 이를 장치로 Push

### 이메일 포맷

이메일 텍스트 메시지의 형식은 다음과 같이 봉투(Envelope)와 컨텐츠(Content)로 구성된다.

![이메일 보안 — 이메일 포맷 그림 4](/assets/images/network-security/theory/09-figure-04.png)

- 봉투
    
    전송하고 배달을 완수하는 데에 필요한 모든 정보가 입력되어 있다.
    
- 컨텐츠
    
    수신자에게 전달하기 위한 데이터를 객체 형태로 구성된다. 컨텐츠는 여러 개의 헤더 라인들과 바디 라인들로 구성되며, 헤더와 바디 사이에는 한 개의 빈 줄로 구분한다. 메일 시스템의 UA 부분에서 처리하는 것이기도 하다.
    
    컨텐츠의 예시는 다음과 같다.
    
    ![이메일 보안 — 이메일 포맷 그림 5](/assets/images/network-security/theory/09-figure-05.png)
    

## MIME

SMTP/5322는 실행 파일이나 바이너리 객체로 전송하지 못한다는 한계가 존재한다. 이를 위헤 바이너리에서 텍스트로 변환하기 위한 UUencode/UUdecode 같은 변환을 사용하거나, Encoded text 형태로 업로드하였다. 또, SMTP는 7 비트 크기의 ASCII 코드를 사용했기 때문에 다국어 텍스트를 전송하지 못했다.

이러한 점들을 해결하기 위해 등장한 것이 MIME(Multipurpose Internet Mail Extension)인데, 이는 RFC 5322 프레임워크의 확장된 버전이다. 

- MIME 헤더의 필드
    - MIME-버전 (MIME-Version) : 1.0
    - 콘텐츠-유형 (Content-Type)
    - 콘텐츠-전송-인코딩 (Content-Transfer-Encoding)
    - 콘텐츠-아이디 (Content-ID)
    - 콘텐츠-표현 (Content-Description)

- 각 헤더 필드의 포맷
    - 키워드 : parameter
        
        ![이메일 보안 — MIME 그림 6](/assets/images/network-security/theory/09-figure-06.png)
        

- MIME 컨텐츠 유형
    
    ![이메일 보안 — MIME 그림 7](/assets/images/network-security/theory/09-figure-07.png)
    
    ![이메일 보안 — MIME 그림 8](/assets/images/network-security/theory/09-figure-08.png)
    

- MIME 필드
    - 컨텐츠-전송-인코딩 (Content-Transfer-Encoding)
        - 메시지 본문을 나타내는 데에 사용
        - 메일 전송에 적합한 형태의 전환 유형
    
    - 컨텐츠 아이디 (Content-ID)
        - 다중 컨텍스트 안에서 MIME 객체를 유일하게 식별할 수 있는 필드
    
    - 컨텐츠 표현 (Content-Description)
        - 본문에 포함된 객체의 텍스트 표현
        - 객체가 읽을 수 없는 형태인 오디오 데이터 같은 경우에 유용함
    
- MIME 전송 인코딩
    
    ![이메일 보안 — MIME 그림 9](/assets/images/network-security/theory/09-figure-09.png)
    

## 2. 이메일 위협과 이메일 보안

이메일 보안의 위협 요소에는 다음과 같은 것들이 있다.

- 인증 관련 위협 (Authentication-related threats) 
기업 이메일 시스템에 허가받지 않은 접근 허용
- 무결성-관련 위협(Integrity-related threats) 
이메일 콘텐츠의 허가받지 않은 수정을 허용
- 기밀성-관련 위협(Confidentiality-related threats) 
민감한 정보의 허가받지 않은 노출을 허용
- 가용성-관련 위협(Availability-related threats) 
종단 사용자가 메일 전송이나 수신하는 걸 방해

이를 조금 더 구체적으로 살펴보면 다음과 같다.

![이메일 보안 — 2. 이메일 위협과 이메일 보안 그림 10](/assets/images/network-security/theory/09-figure-10.png)

![이메일 보안 — 2. 이메일 위협과 이메일 보안 그림 11](/assets/images/network-security/theory/09-figure-11.png)

## 3. S/MIME

S/MIME(Secure/Multipurpose Internet Mail Extension)이란 RSA PKCS #7을 MIME 인터넷 이메일 형식에 추가한 것을 말한다. 다음과 같은 기능이 존재한다.

![이메일 보안 — 3. S/MIME 그림 12](/assets/images/network-security/theory/09-figure-12.png)

- S/MIME Content Type

![이메일 보안 — 3. S/MIME 그림 13](/assets/images/network-security/theory/09-figure-13.png)

SignedData, EnvelopedData, CompressedData는 기본적으로 BER 포맷에 따라 Byte String으로 인코딩되어 있는 데이터이다.

- Enveloped data 생성 과정 (= 송신자가 메일을 전송할 때 Data가 생성되는 과정)
    
    ![이메일 보안 — 3. S/MIME 그림 14](/assets/images/network-security/theory/09-figure-14.png)
    

이를 받은 수신자는 다음과 같은 과정으로 데이터를 얻게 된다.

1. Enveloped Data가 어떤 Byte String으로 인코딩 되어있는 지(주로 Base64)를 확인하고, 이를 디코딩한다.
2. RecipientInfo 에서 어떤 공개키 인증서를 사용했는 지를 확인하고, 해당 공개키 인증서와 짝이 되는 개인 키를 찾아서 암호화된 세션키를 복호화한다.
3. 복호화한 세션키로 암호화된 Content 내용을 복호화한다. 

- Sign data 생성 과정
    
    ![이메일 보안 — 3. S/MIME 그림 15](/assets/images/network-security/theory/09-figure-15.png)
    

이를 받은 수신자는 다음과 같은 과정으로 데이터를 얻게 된다.

1. Sign Data가 어떤 Byte String으로 인코딩 되어있는 지(주로 Base64)를 확인하고, 이를 디코딩한다.
2. 서명자의 정보(SignerInfo)에 포함된 공개 키 인증서를 확인(올바른 인증서인지 확인)하고, 해당 인증서 안의 공개키 인증서로 암호화된 메시지 다이제스트를 복호화한다. 
3. SignerInfo에 포함된 메시지를 다이제스트 하는 데에 사용한 알고리즘을 확인하여 메시지 다이제스트 내용을 풀어낸다.
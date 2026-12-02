---
title: "6. 키 분배"
title_order: 6
description: "키 분배에 관한 네트워크 보안 이론."
date: 2026-12-02 23:34:38 +0900
categories: [Network Security, Theory]
tags: [network-security]
---

## 1. 대칭키 분배

키 분배란 암호 통신을 위해 통신 당사자들이 키를 확보하는 과정이라 할 수 있다. 대칭키를 분배하는 것은 **기밀성(= 키를 교환하는 사람들만 알아야 함)**과 **인증(악의적인 공격자가 아니라 통신하는 대상과 키를 나눠가져야 함)**의 문제가 있다.

키를 분배하는 방법은 다음과 같은 네 가지가 있다.

1. A가 키를 생성(선택) 후에 B에게 직접적(= Secure channel)으로 전달하기
2. 제 3자가 키를 A와 B에게 직접 전달하기 (이 때, 제 3자는 Trusted Thrid Party, Honset broker와 같이 믿을 수 있는 사람이어야 한다.)
3. A와 B의 공유키로 암호화하여 상대방에게 전송하기
4. A와 B가 제 3자인 C와 암호화된 연결(Secure channel)이 확립되어 있다면, C가 암호화된 링크를 통해서 A와 B에게 키를 전달하기 (이를 Key distrubution center라 한다.)

- KDC 키 분배 절차
    
    ![키 분배 — 1. 대칭키 분배 그림 1](/assets/images/network-security/theory/06-figure-01.png)
    
    1. A가 B와 통신을 원하면 연결 요청 패킷을 KDC에 전송한다. (A와 KDC 사이의 통신은 A와 KDC가 공유하고 있는 영구키로 암호화하여 사용한다.)
    2. KDC가 연결 요청 후에 KDC는 일회용 세션키인 K를 생성한다.
        
        2-1. K를 A와 공유하고 있는 영구키로 암호화하여 A에게 전송한다.
        
        2-2. 동일한 방법으로 KDC는 이 세션키 K를 B와 공유하고 있는 영구키로 암호화한 뒤에 B에게 전송한다.
        
    3. A와 B는 공유 받은 세션키로 서로 통신을 시도한다. 
    
- KDC 키 분배의 의미
    
    KDC가 존재하지 않고 노드끼리 1:1 관계로 직접적인 연결이 되어 있다면, M개의 노드끼리 암호화된 통신을 하려면 M^2번의 키 교환이 이뤄져야 한다. 그에 반해 KDC가 있다면 M개의 노드는 M번의 키 교환만 하면 된다.
    
     
    

## 2. 공개키 분배

공개키를 분배하는 문제에는 기밀성을 논할 필요가 없다. (= 키 자체가 이미 공개적이므로) 단, 공개키가 정말 그 사람의 것이 맞는 지를 확인하는 것이 필요하다. (= 혹시 공격자의 것이 아닌 지를 확인해야 한다.) 

- 안전한 (소유자가 확인된) 공개키 전달 방법
    - 소유자를 직접적으로 만나서 확인하기 (= Secure channel)
    - 공개키 인증서(Public key certificate by TTP) 사용하기
        
        공개키와 키 소유자의 사용자 ID로 구성된 문서이다. 또, 해당 문서를 신뢰할 만한 제 3자(= 정부기관 혹은 금융기관 같은 모두가 신뢰할 만한 인증 기관, Certificate authroty)가 서명을 한다.
        

- 공개키 인증서 활용
    
    ![키 분배 — 2. 공개키 분배 그림 2](/assets/images/network-security/theory/06-figure-02.png)
    
    위 그림처럼 CA의 서명을 검증하려면 CA의 공개키를 알고 있어야 한다. 그렇다면 CA의 공개키는 어떻게 안전하게 확보할 수 있는가?
    
    이는 다음과 같이 운영체제가 단말에 저장하고, 단말에 저장된 CA는 믿을만한 CA(= Root CA) 이므로, 여기서 인증서를 발급하는 또 다른 CA와 접근할 수 있다.
    
    ![키 분배 — 2. 공개키 분배 그림 3](/assets/images/network-security/theory/06-figure-03.png)
    

- 공개키를 이용한 비밀키 분배 방법
    - DH 키 교환을 이용하기
    
    - 공개키 인증서 활용하기
        1. 암호화할 메시지를 준비한다.
        2. 일회용 세션키를 이용하는 대칭암호 기법으로 메시지를 암호화한다.
        3. 수신자의 공개키를 이용해서 그 세션키를 암호화한다.
        4. 암호화된 세션키를 메시지에 첨부하여 수신자에게 보낸다.

- X.509 인증서
    
    표준화된 공개 인증서로, 공개키 인증서 규격에 대한 표준 혹은 공개키 인증서의 공개 저장소(이를 디렉터리라고 한다.)에 대한 것이다. 다음은 X.509의 형식이다.
    
    ![키 분배 — 2. 공개키 분배 그림 4](/assets/images/network-security/theory/06-figure-04.png)
    
- 인증서 체인(Chain of certificate)
    
    X.509 인증서를 검증하기 위해서는 믿을만한 CA가 있어야 한다. 그러나 모든 CA 정보를 갖고 있을 수는 없기 때문에, 검증을 위한 정보를 사슬처럼 구성하는 것을 말한다. 이는 다음과 같은 구성이 된다.
    
    ![키 분배 — 2. 공개키 분배 그림 5](/assets/images/network-security/theory/06-figure-05.png)
    
    B의 공개키는 X2라는 CA가 발행해주었고, X2는 X1이라는 CA가 발행해준 모습을 나타낸 것이다. 공개키 인증서를 확인하려는 사용자 A는 X1의 공개키를 갖고 있다면, X2의 공개키를 확보하여 B의 공개키 인증서를 검증할 수 있게 된다.
    
    인증서 체인은 다음과 같은 계층적인 구조를 가질 수도 있다.
    
    ![키 분배 — 2. 공개키 분배 그림 6](/assets/images/network-security/theory/06-figure-06.png)
    
    이러한 구조에 따라 A가 B의 인증서를 얻기 위한 과정은 다음과 같을 것이다.
    
    ![키 분배 — 2. 공개키 분배 그림 7](/assets/images/network-security/theory/06-figure-07.png)
    

- 취소 인증서 목록(Certificate revocation list)
    
    각 CA는 취소했지만 유효 기간이 아직 끝나지 않은 인증서 목록을 보관한다. 취소된 인증서들은 사용자에게 발행한 것과 다른 CA들에게 발행한 것을 모두 포함한다. 또, 그 취소 목록을 디렉터리에 공개한다.
    

## 3. 공개키 기반 구조

공개키 기반구조(Public key infrastructure)란 RFC 2822(Internet Security Glossary)에서 정의한 디지털 인증서를 생성하고, 관리하고, 저장하고, 배분하며 취소하는 데 필요한 인프라(= 하드웨어, 소프트웨어, 정책 및 절차 등)을 말한다. 안전, 편리 및 효율적으로 공개키를 획득하기 위해 개발되었다.

구조적으로 다음과 같이 되어있다.

![키 분배 — 3. 공개키 기반 구조 그림 8](/assets/images/network-security/theory/06-figure-08.png)

구성 요소는 다음과 같다.

- 종단 개체(End entity) : 공개키를 사용하는 사용자
- 인증기관 (CA: Certificate authority) : 인증서의 핵심적인 역할을 수행
- 등록기관 (RA: Registration authority) : CA에게 등록하려는 사용자 및 공개키를 검증하는 역할을 수행 (= CA의 일부 업무를 대행하는 역할)
- CRL 발행자 (CRL issuer)
- 저장소 (Repository)

관리하기 위한 기능은 다음과 같다.

- 등록(Registration)
- 초기화(Initialization)
- 인증서 발급 - 인증 (Certification)
    
    사용자 인증(Authentication)과는 다름에 주의해야 한다.
    
- 키 쌍 복구(Key pair recovery)
- 키 쌍 갱신(Key pair update)
- 취소 요청(Revocation request)
- 교차 인증(Cross certification)
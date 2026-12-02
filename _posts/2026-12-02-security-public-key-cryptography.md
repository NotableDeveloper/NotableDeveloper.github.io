---
title: "4. 공개키 암호"
title_order: 4
description: "공개키 암호에 관한 네트워크 보안 이론."
date: 2026-12-02 23:34:38 +0900
categories: [Network Security, Theory]
tags: [network-security]
---

## 1. 공개키 암호 개념

공개키 암호는 1976년에 Diffie와 Hellman에 의해 최초로 제안된 암호 체계이다. 수학적 함수에 근거하여(= 대체 및 치환에 근거하여) 서로 다른 두 개의 키를 이용하는 비대칭 방식의 암호이며 기밀성, 키 분배, 인증에서 뛰어난 성능을 보인다.

- 구성 요소
    - 평문(Planintext)
    - 암호 알고리즘(Encryption algorithm)
    - 공개키와 개인키(Public key and private key)
    - 암호문(Ciphertext)
    - 복호 알고리즘(Decryption algorithm)
    
- 공개키로 암호화하기
    
    ![공개키 암호 — 1. 공개키 암호 개념 그림 1](/assets/images/network-security/theory/04-figure-01.png)
    
    <u><strong>Alice의 공개키로 암호화하면, 복호화를 할 땐 Alice의 개인키로 복호화해야 한다.</strong></u> 이러한 경우가 일반적으로 공개키 암호를 사용하는 방식이다.
    
- 개인키로 암호화하기
    
    ![공개키 암호 — 1. 공개키 암호 개념 그림 2](/assets/images/network-security/theory/04-figure-02.png)
    
    Bob의 개인키로 암호화하고, Bob의 공개키로 복호화
    
    <u><strong>Alice의 개인키로 암호화하면, 복호화를 할 땐 Alice의 공개키로 복호화해야 한다.</strong></u> 이러한 경우는 전자 서명(송신 측이 개인키를 소유하고 있는 지를 확인)에 해당한다.
    
- 공개키 암호의 암호화 및 복호화 방식
    - 암호화 및 복호화 과정에서 한 쌍의 키(공개키 및 개인키)가 필요하다.
    - 메시지 암호화는 송신자가 <u><strong>수신자의 공개키를 이용하여</strong></u> 암호화한다.
        - 암호문은 <u><strong>수신자의 개인키로 복호화</strong></u>한다.
        - 만약 송신자가 수신자의 개인키를 갖고 있고, 그 키를 통해 암호화한다면 해당 암호문은 수신자의 공개키만 갖고 있다면 누구나 복호화를 할 수 있다.
    - 그 사람의 공개키로 복호화 된다는 것은 그 사람의 개인키로 암호화했다는 것을 의미하므로, 전자적인 서명이 이뤄진 것이라 볼 수 있다.
    
    - 키 교환
        - 암호화에 사용할 대칭키를 교환하는 과정을 말한다. (대칭키를 사용하는 이유는 수신자의 공개키로 암호화하는 것이 너무 느려서 <u>양 쪽에서 동일한 키를 사용하는 것이 낫기 때문이다.</u>)
        - 양 측이 대칭키를 교환하는 방식에는 Block 암호에 사용할 <u><strong>대칭키를 공개키로 암호화해서 전송</strong></u>(매번 메시지를 공개키 방식으로 암호화하는 것보다 합리적이다.) 하거나 키의 일치함(Key agreement)을 확인하는 방법을 사용하는 것이 있다.
        

## 2. 공개키 암호 요건

- 사용성 측면
    
    ![공개키 암호 — 2. 공개키 암호 요건 그림 3](/assets/images/network-security/theory/04-figure-03.png)
    
- 보안성 측면
    
    ![공개키 암호 — 2. 공개키 암호 요건 그림 4](/assets/images/network-security/theory/04-figure-04.png)
    

- 옵션
    
    2개의 키 중에 어느 하나를 암호화에 사용하면 다른 하나는 복호화에 사용할 수 있다. (단, RSA만 이 조건을 만족한다.)
    
    ![공개키 암호 — 2. 공개키 암호 요건 그림 5](/assets/images/network-security/theory/04-figure-05.png)
    

## 3. 공개키 암호 알고리즘

![공개키 암호 — 3. 공개키 암호 알고리즘 그림 6](/assets/images/network-security/theory/04-figure-06.png)

1. **RSA** 
    
    암호화 및 복호화, 디지털 서명, 키 교환의 기능이 가능한 알고리즘이며, 1978년도에 공개되었다. 이름의 유래는 알고리즘을 고안해낸 Ron **R**ivest, Adi **S**hamir, Len **A**dleman의 이름을 따서 만들어졌다.
    
    - 암호화 및 복호화 방식
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 7](/assets/images/network-security/theory/04-figure-07.png)
        
    
    - 알고리즘 요건
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 8](/assets/images/network-security/theory/04-figure-08.png)
        
    
    - 키 생성 과정
        
        키 생성이란 위와 같은 조건에서 등장하는 e, d, n의 쌍을 찾는 과정을 말한다.
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 9](/assets/images/network-security/theory/04-figure-09.png)
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 10](/assets/images/network-security/theory/04-figure-10.png)
        
    
    - 키 생성 예시
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 11](/assets/images/network-security/theory/04-figure-11.png)
        
    
    **조금 더 구체적인 예시)**
    
    ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 12](/assets/images/network-security/theory/04-figure-12.png)
    
    - RSA 공격 방법
        - 수학적인 방법
            
            ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 13](/assets/images/network-security/theory/04-figure-13.png)
            
        
        - 타이밍 공격
            
            ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 14](/assets/images/network-security/theory/04-figure-14.png)
            
        
        - 선택 암호문 공격
            
            ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 15](/assets/images/network-security/theory/04-figure-15.png)
            
            - OAEP (=Optimal Asymmetric Encryption Padding)
                
                RSA는 난수를 사용하지 않으므로, 같은 메시지에 대한 암호문이 항상 같다는 약점이 있다. 이를 보완하기 위해, 실제 RSA를 사용할 때에는 난수를 사용하여 아래와 같은 구조를 갖는 OAEP를 사용한 암호화를 진행한다. 
                
                ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 16](/assets/images/network-security/theory/04-figure-16.png)
                
    
2. **DH(Diffle hellman)**
    
    키 교환을 위한 키 일치 프로토콜을 지원하는 알고리즘이다. 키 교환에 사용되는 비밀키(대칭키)는 상대가 나를 위해 공개한 키와 나의 개인키(= 그 상대를 위해 생성된 키)를 이용하여 생성하여 서로 공유하는 것이다. <u><strong>이산대수 문제에 근거</strong></u>하여 만들어진 알고리즘이다.
    
    - 이산대수 문제
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 17](/assets/images/network-security/theory/04-figure-17.png)
        
    
    - DH의 원리
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 18](/assets/images/network-security/theory/04-figure-18.png)
        
    
    - DH를 이용한 키 교환 절차
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 19](/assets/images/network-security/theory/04-figure-19.png)
        
    
     
    
    - DH 증명
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 20](/assets/images/network-security/theory/04-figure-20.png)
        
    
    - DH를 이용한 키 교환 예시
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 21](/assets/images/network-security/theory/04-figure-21.png)
        
    
    - 중간자 공격(Man In The Middle Attack)
        
        키 교환 과정에서 공격자가 개입하여 Active attack이 가능하다. 다음과 같은 절차로 이루어진다.
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 22](/assets/images/network-security/theory/04-figure-22.png)
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 23](/assets/images/network-security/theory/04-figure-23.png)
        
        위와 같이 공격을 하면 다음과 같이 된다.
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 24](/assets/images/network-security/theory/04-figure-24.png)
        
        또, 공격자는 다음과 같은 응용이 가능해진다.
        
        ![공개키 암호 — 3. 공개키 암호 알고리즘 그림 25](/assets/images/network-security/theory/04-figure-25.png)
        
        이러한 공격에 대응하기 위해서는 키 교환 시에 상대방을 확인하는 <u><strong>인증</strong></u>이 필요하게 된다.
        
    
3. **DSS** 
    
    디지털 서명 기능만 존재하는 알고리즘이다.
    
4. **타원 곡선**
    
    ECDSA(전자서명), ECDH(키 교환), ECIES(암호화, 복호화)의 기능이 있는 알고리즘이다.
    

## 4. 디지털 서명

이전에 살펴본 대칭키를 사용한 MAC은 다음과 같이 해시를 사용하여 메시지의 무결성 및 소스 인증을 가능하게 한다.

![공개키 암호 — 4. 디지털 서명 그림 26](/assets/images/network-security/theory/04-figure-26.png)

그러나, 비밀키를 송신자와 수신자가 공유하기 때문에 <u><strong>부인방지가 불가능</strong></u>하다. 이를 해결하기 위해 공개키 암호를 사용한 MAC이 등장하였다. (= 전자서명의 등장)

이를 도식화하면 다음과 같다.

![공개키 암호 — 4. 디지털 서명 그림 27](/assets/images/network-security/theory/04-figure-27.png)

- RSA-PSS 부호화와 서명 생성 과정
    
    ![공개키 암호 — 4. 디지털 서명 그림 28](/assets/images/network-security/theory/04-figure-28.png)
    

![공개키 암호 — 4. 디지털 서명 그림 29](/assets/images/network-security/theory/04-figure-29.png)
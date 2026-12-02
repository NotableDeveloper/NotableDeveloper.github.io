---
title: "5. 인증"
title_order: 5
description: "인증에 관한 네트워크 보안 이론."
date: 2026-12-02 23:34:38 +0900
categories: [Network Security, Theory]
tags: [network-security]
---

## 1. 인증이란?

B가 제시된 A의 ID에 대한 확인을 말한다. 여기서 A와 B는 사람이나 컴퓨터 모두를 지칭한다. 한 쪽에서 일방적으로 확인하는 것 말고도, 서로 간의 인증을 하는 것도 가능하다. 이를 상호 인증이라 한다.

- 인증의 단계
    - 식별 단계(Identification step)
        
        보안 시스템에 식별자를 제시하는 단계이다. 식별자는 주의해서 지정되어야 하는데, 그 이유는 인증된 신원은 접근 통제 서비스와 같은 추가적인 보안 서비스의 기본 조건이기 때문이다.
        
    - 검증 단계(Verification step)
        
        개체와 식별자를 묶어서 입증할 수 있도록 인증 정보를 제시하고 생성하는 단계이다.
        
- 인증 방법
    - 개인이 알고 있는 것(Something the individual knows)을 묻기
        
        ex) 비밀번호, 개인 식별 번호(PIN), 사전에 작성된 질의에 대한 응답
        
    
    - 개인이 소지하고 있는 것(Something the individual possesses)을 확인하기
        
        ex) 암호 키, 전자 키 카드, 스마트 카드, 물리적인 키 등등 (이러한 유형의 인증자를 Token이라 한다.)
        
    
    - 개인 자체(Something the individual is, 정적 생체 정보)를 확인하기
        
        ex) 지문, 망막, 안면 등을 통한 인식
        
    
    - 개인이 수행하는 것(Something the individual behaves, 동적 생체 정보)을 확인하기
        
        ex) 음성 패턴, 수기한 문자, 타이핑 리듬 등에 의한 인식
        

- 인증 구분
    - Standalone에서의 인증
        
        단말기 앞에서 행해지는 인증을 말한다. 우리가 컴퓨터나 스마트폰에 접근하기 위해 비밀번호를 입력하는 것이 여기에 속한다. 
        
        여기서 생각해야 하는 Issue는 대부분 비밀번호에 대한 것들이고, 몇 가지 예를 들자면 비밀번호의 [Cracking](https://hyeyoo.com/30) / Guess를 방지하거나 Shoulder surfing(비밀 번호를 훔쳐보는 행위) 방지, Smudge(손 자국을 보고 비밀번호를 유추하는 행위)에 대한 것들이 있다.  
        
    
    - 네트워크 상의 원격 인증
        
        웹 페이지에서 로그인하는 행위를 말한다. (= 네트워크를 거쳐야 하는 인증 행위) 여기에서는 도청이나 [Replay](http://word.tta.or.kr/dictionary/dictionaryView.do?word_seq=054296-1), 위조 및 변조에 대한 Issue가 존재한다.
        

## 2. 대칭 키 인증 방식

- 단순한 인증(Sample authentication)
    
    ![인증 — 2. 대칭 키 인증 방식 그림 1](/assets/images/network-security/theory/05-figure-01.png)
    
    위와 같이 가장 단순한 형태의 인증 방식으로, Bob이 사전에 등록된 Alice의 패스워드를 갖고 있는 상황에서 Alice가 인증을 시도하는 형태이다. Standalone에서는 문제 없는 방식이지만, 네트워크 인증에는 불충분한 인증 방식이다. 본인 확인과는 별개인 인증 방식이고, Replay attack에 취약하기 때문이다.
    
- Replay attack
    
    ![인증 — 2. 대칭 키 인증 방식 그림 2](/assets/images/network-security/theory/05-figure-02.png)
    
    Replay attack란 위 이미지처럼 공격자(Trudy)가 유효한 메시지를 알아내서(= 메시지 도청, Guess 등 어떠한 수단을 동원해서 알아내서) 다시 재전송하는 공격을 말한다. 
    
- 패스워드 보호
    
    ![인증 — 2. 대칭 키 인증 방식 그림 3](/assets/images/network-security/theory/05-figure-03.png)
    
    패스워드는 보통 여러 곳에서 동일한 것을 사용하는 경향이 있으므로, 한 곳에서 패스워드가 노출되면 다른 곳에서도 똑같이 사용될 수 있다는 문제점이 있다. 이를 방지하기 위해 Hash 값을 대신 사용할 수는 있겠으나, (= Hash를 안쓰는 곳이 있거나, Hash를 만드는 알고리즘이 다를 수 있으므로 어느 정도는 안전할 수 있다.) Replay attack는 여전히 가능하다.
    
- Challenge response
    
    ![인증 — 2. 대칭 키 인증 방식 그림 4](/assets/images/network-security/theory/05-figure-04.png)
    
    Replay attack를 방지하기 위한 방법으로, 인증 시도하면 일회성 Nonce 값(Random number)을 인증을 시도하는 측(Alice)에 부여해서 Nonce 값과 Alice의 패스워드를 사용하여 특정한 값을 만들어 인증을 시도한다. 이러한 방식이면 Alice의 메시지를 중간에 알아내어 Replay attack를 시도하여도, 이전과는 다른 Nonce 값이 주어지기 때문에 인증에 실패하게 된다.
    
- 대칭 키 활용 인증
    
    ![인증 — 2. 대칭 키 인증 방식 그림 5](/assets/images/network-security/theory/05-figure-05.png)
    
    Challenge response 방식에서 대칭 키까지 활용하는 방식이다. (위 이미지에서 R = nonce 이다.) 해당 방식의 경우에는 대칭 키를 공유하는 것을 고려해야 한다.
    
- 상호 인증(Mutual authentication)
    
    ![인증 — 2. 대칭 키 인증 방식 그림 6](/assets/images/network-security/theory/05-figure-06.png)
    
    Alice(송신측, 유저)도 Bob(수신측, 서버 혹은 사람)을 인증해야 하는 경우에 사용한다. 서로 가진 대칭 키와 세션동안 주어진 R(Nonce) 값을 사용하여 서로 간의 인증을 하는 방식이다. 
    
    위 방식은 Alice는 Bob의 인증을 받을 수 있지만 Bob은 Alice의 인증을 신뢰할 수 없다. 왜냐하면 Alice가 Bob에게 보내는 인증이 Replay attack 일 수도 있기 때문이다.
    
    이를 해결하기 위해서 다음과 같은 방식이 가능하다.
    
    ![인증 — 2. 대칭 키 인증 방식 그림 7](/assets/images/network-security/theory/05-figure-07.png)
    
    이전에는 R 값을 서로 동일한 값을 사용하였으나, 서로 다른 값을 사용하여 인증하는 것이다. 이러한 방식이면 Replay는 방지할 수 있게 된다.
    
    그러나 위 방식은 다음과 같은 공격이 가능하다.
    
    ![인증 — 2. 대칭 키 인증 방식 그림 8](/assets/images/network-security/theory/05-figure-08.png)
    
    1. Trudy가 Bob에게 Alice인 척하여 인증을 요구한다.  
    2. Bob은 Trudy에게 받은 Nonce 값과 대칭 키로 값을 생성하고, 또 다른 Nonce 값을 생성하여 답장한다. 
    3. Trudy는 Bob이 만든 Nonce 값으로 인증을 요청한다.  
    4. Bob은 자신이 만든 Nonce 값과 대칭 키로 값을 생성하고, 2번에서 만든 것과는 다른 새로운 Nonce 값(= 결국 쓰이지는 않음)을 Trudy에게 답장한다.
    5. Trudy는 2번에서 Bob이 생성한 Nonce 값과 대칭 키를 사용한 값을 수신 받았으므로 이를 통해 Bob에게 인증을 받는다.
    
    Replay는 방지할 수 있으나, 2번에서 Bob이 생성한 Nonce 값을 공격자가 알아낸다면 대칭 키를 모르더라도 Bob이 인증을 위한 값을 생성하고, 그 값으로 인증을 시도하면 성공하게 된다. Bob의 입장에서는 자기가 만들어낸 암호화된 값을 자기가 돌려받는 것이 된다.
    
    이를 방지하는 것으로는 다음과 같은 방법이 있다.
    
    ![인증 — 2. 대칭 키 인증 방식 그림 9](/assets/images/network-security/theory/05-figure-09.png)
    
    암호화를 할 때, 누가 암호화를 하는 지에 대한 정보를 넣어두는 것이다. 이렇게 한다면, 앞선 공격의 문제점인 자기가 만든 암호화된 값을 자기가 다시 돌려받는 것을 방지할 수 있다.
    

## 3. 공개 키 인증 방식

다음은 이후에 나올 내용에 대한 Notation이다.

![인증 — 3. 공개 키 인증 방식 그림 10](/assets/images/network-security/theory/05-figure-10.png)

- 공격 Scheme (공개 키 인증에 대한 공격 및 대응 방식)
    
    공개 키 인증도 마찬가지로 Challenge response 방식을 사용한다. 이를 공개 키를 이용한다면 다음과 같이 Alice에 대한 Challenge는 공개 키로 암호화되고, Alice는 개인 키로 복호화하여 Bob에게 전송한다.
    
    ![인증 — 3. 공개 키 인증 방식 그림 11](/assets/images/network-security/theory/05-figure-11.png)
    
    이러한 방식은 다음과 같은 문제점이 있다.
    
    ![인증 — 3. 공개 키 인증 방식 그림 12](/assets/images/network-security/theory/05-figure-12.png)
    
    위의 상황이 Alice가 Bob에게 인증을 요청하는 것이라 가정하자. Alice가 인증을 요청했는데 중간에 악의적인 공격자 Trudy가 이전의 Alice가 보낸 암호화된 메시지를 보낸다면, Alice는 인증을 위해 자신이 가진 개인 키로 해당 암호문을 풀어 Trudy에게 보낼 수도 있다. 즉, Trudy는 인증 프로토콜을 사용하여 Bob인 척 위장하여 Alice에게 무엇이든 복호화 시킬 수 있게 된다.
    
    이를 방지하기 위해서는 메시지 암호화를 위한 키 쌍과 인증을 위한 키 쌍을 별도로 사용해야 한다.
    
- 공개 키 인증 프로토콜
    
    공개키 인증 방식에 Challenge response에 서명을 추가하는 방법도 존재한다.
    
    ![인증 — 3. 공개 키 인증 방식 그림 13](/assets/images/network-security/theory/05-figure-13.png)
    
    챌린지에 대한 응답 값으로 서명을 사용하는 것인데, 이는 앞서 본 것처럼 악의적인 공격자가 Alice에게 무엇이든 서명하도록 할 수 있으므로 안전하지 않다. 이 방법도 역시 인증과 전자 서명에 서로 다른 키 쌍을 사용하도록 해야 한다.
    

- 세션 키
    
    하나의 세션에서 암호화나 인증, MAC에 사용되는 키를 말한다. 보통 대칭 키가 세션 키로 사용되며, 보통 인증을 하면서 세션 키를 교환하게 된다.
    

- 인증과 세션 키 교환
    
    ![인증 — 3. 공개 키 인증 방식 그림 14](/assets/images/network-security/theory/05-figure-14.png)
    
    위 상황은 Alice가 Bob에게 인증을 요구한 상황이다. Bob은 Alice에게 인증을 위한 대칭 키를 하나 생성하고 Alice의 공개 키로 암호화하여 Nonce값과 함께 보낸다. 이를 수신 받은 Alice는 자신의 개인 키로 복호화하고, 다시 Bob의 공개 키로 암호화한다. 또, 새로운 Nonce 값과 함께 Bob에게 보낸다.
    
    암호화를 통한 안전한 인증 방식이지만 상호 인증은 불가능하다. 왜냐하면 Bob의 개인 키를 사용하는 부분이 없으니, Alice가 Bob을 인증하는 것은 불가능하다. (= Alice가 Bob이 개인 키를 갖고 있는 지를 증명해낼 방법이 없다.)
    
    상호 인증을 하려면 다음과 같이 서명을 사용하면 된다.
    
    ![인증 — 3. 공개 키 인증 방식 그림 15](/assets/images/network-security/theory/05-figure-15.png)
    
    이전과 같은 상황에서 이번에는 Bob의 개인 키로 암호화하여 보내고, Alice가 이를 Bob의 공개 키로 복호화 한 뒤에 다시 자신의 개인 키로 암호화하여 Bob에게 보내는 것이다. 이러면 둘 다 서로가 가진 개인 키를 증명할 수 있으므로 상호 인증은 가능해지지만, 개인 키가 노출된다는 문제가 있다. 
    
    (공개 키를 이용하는 암호화는 처음에 공개 키로 암호화하고, 개인 키로 복호화를 한다. 또, 공개 키를 이용하는 서명은 처음에 개인 키로 암호화하고, 공개 키로 복호화를 한다.)
    
    개인 키가 노출되는 것을 막기 위해 또 아래와 같이 서명을 암호화하여 사용하면 된다.
    
    ![인증 — 3. 공개 키 인증 방식 그림 16](/assets/images/network-security/theory/05-figure-16.png)
    
    앞선 방법과 마찬가지로 Alice가 인증을 요청하면 Bob은 자신의 개인 키로 암호화한 것을 Alice의 공개 키로 암호화하여 보내면, Alice는 자신의 개인 키로 복호화하고, Bob의 공개 키로 복호화 하여 풀어내어 R을 얻어낸다. R을 얻어내면 이어서 자신의 개인 키로 암호화하고, Bob의 공개 키로 암호화하여 Bob에게 전송한다.
    

## 4. Perfect forward secrecy

- 문제 상황
    
    ![인증 — 4. Perfect forward secrecy 그림 17](/assets/images/network-security/theory/05-figure-17.png)
    
    PFS(Perfect forward secrecy)란 위와 같은 문제 상황처럼 키가 노출되어도 암호문이 복호화되지 않도록 하는 문제에 대해 다룬다.
    
    Alice와 Bob이 공유하는 키는 PFS를 위해서 암호화에 사용하면 안된다. 대신 세션 키를 사용한 뒤에 완벽히 지우는 방법을 택할 수 있는데, 여기서 문제는 세션 키를 어떻게 교환할 것인 지를 생각해야 한다.
    
    이를 위해서 가장 간단한 방법은 다음과 같은 것이 있다.
    
    ![인증 — 4. Perfect forward secrecy 그림 18](/assets/images/network-security/theory/05-figure-18.png)
    
    서로 공유하는 키를 바탕으로 세션 키를 암호화하여 보내는 것이다. 이는 악의적인 공격자가 암호화된 세션 키를 도청하여 갖게 될 수 있으며, 훗날 Alice와 Bob의 공개 키를 알게 된다면 암호문의 내용을 복호화 할 수 있게 된다. (= PFS가 지켜지지 않음.)
    
    위와 같은 문제를 예방하기 위해, 키 교환을 위한 DH(Diffle-Hellman) 알고리즘을 사용할 수는 있으나 문제점이 존재한다. 
    
    먼저, DH를 사용하면 세션 키를 다음과 같이 생성할 수 있다.
    
    ![인증 — 4. Perfect forward secrecy 그림 19](/assets/images/network-security/theory/05-figure-19.png)
    
    PFS를 실현하기 위해서는 Alice의 개인 키와 Bob의 개인 키를 삭제해야 한다. 그런데 이를 삭제하면 세션 키를 생성할 수 없게 된다. 왜냐하면 DH는 공개 키와 개인 키를 사용하여 공유 키를 생성해내는 개념이기 때문이다. 또, DH의 취약점인 MITM(중간자 공격)을 방지하기 위해 매번 인증을 해야 하는데, 키를 만들 수 없기 때문에 인증이 불가능해진다. 
    
    이를 조금 더 보완하기 위해 다음과 같은 방법을 사용할 수 있다.
    
    ![인증 — 4. Perfect forward secrecy 그림 20](/assets/images/network-security/theory/05-figure-20.png)
    
    Alice가 Bob에게 인증을 요청하면, Bob은 Alice에게 자신의 개인 키를 이용하여 세션 키를 생성하고, Alice의 공개 키로 암호화한다. 이후 자신의 개인 키로 서명을 만들어서 Alice에게 전송한다. 이를 수신 받은 Alice는 Bob의 공개 키로 서명을 풀어내고, 그 내용을 다시 자신의 개인 키로 복호화한다. 이후 자신의 개인 키로 세션 키를 생성하여 Bob의 공개 키로 암호화한 다음, 자신의 개인 키로 서명을 만들어서 다시 Bob에게 보낸다.
    
    이와 같은 방법은 공격자가 Bob과 Alice의 비밀 키를 취득하더라도 세션 키를 복구하는 것은 불가능하다.
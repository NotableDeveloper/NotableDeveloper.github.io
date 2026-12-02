---
title: "1. 보안 기초 개념"
title_order: 1
description: "정보 보안의 목표와 OSI 보안 구조의 공격, 서비스, 메커니즘을 살펴본다."
date: 2026-12-02 23:07:13 +0900
categories: [Network Security, Theory]
tags: [network-security, cia, osi]
---

- 정보 보안 : 정보 시스템 자원(H/W, S/W, F/W, 정보, 데이터, 통신망 등등)의 무결성, 가용성, 기밀성을 보전하기 위한 <u>기술, 제도, 절차, 인력, 교육</u>을 말한다.

## 정보 보안의 목표(CIA)

- 기밀성(Confidentiality)
    - 의도하지 않은 자원의 노출을 방지하는 것을 말한다. 정보의 비밀을 유지하는 것을 의미하기도 한다.
- 무결성(Integrity)
    - 의도하지 않은 자원의 변경을 방지하는 것을 말한다.
    - 이 때, 데이터베이스에서 등장하는 개념인 트랜잭션과는 다르다. (시스템의 오류로 인한 데이터 무결성은 정보 보안에서 다루는 문제가 아니라는 것이다.) 정보 보안에서 다루는 데이터 무결성이란 <u><strong>악의적인 공격자에 의해</strong></u> 데이터나 시스템의 변경을 방지하는 것을 말한다.
- 가용성(Availability)
    - 의도된 자원의 이용 범위를 유지하는 것을 말한다.
    - 사용자가 너무 많아 시스템이 부하되는 것은 가용성에 해당하지 않는다. 무결성과 마찬가지로 <u><strong>악의적인 공격자에 의해</strong></u> 자원의 이용 범위가 제한되는 것을 말한다. 간단한 예로 다음과 같은 상황이다.
        - 악의적인 공격에 의해 접근 권한이 있는 사람이 접근하지 못하는 경우.
        - 악의적인 공격에 의해 시스템 용량 범위에 있는데 시스템을 사용하지 못하는 경우.


## 추가적인 정보 보안 목표

- 인증(Authenticity) : 데이터가 유효한 것인 지를 목표로 한다.
    - 신원 인증 : 송신, 수신이 유효한 대상인지
    - 메시지 인증 : 송신자가 보낸 데이터가 유효한 것인지

- 책임(Accountability) : 어떤 작업에 대해 책임을 묻는 것을 목표로 한다. (포렌식과 연관된 내용이기도 하다.)
    - 부인 봉쇄 : 데이터 송수신을 할 때 책임을 묻도록 하는 것. (기록을 남겨서 부적절한 행위에 대해 처벌을 내릴 수 있음.)
    - 억제 : 사전 예방 혹은 사후 처벌을 통해 부적절한 행위에 대해 억제하는 것.
    - 침입 탐지 및 예방
    - 사후 복구
    - 법적인 조치

## OSI 보안 구조

앞서 나온 정보 보안 목표들을 달성하기 위하여 등장한 모델 및 표준이 OSI 보안 구조이다. 다음과 같은 것들이 있다.

- 보안 공격(Security attack) : 정보의 안전성을 침해하는 행위이며, 소극적(Passive)인 공격과 적극적(Active)인 공격이 존재한다.
    - Passive attack

        ![Bob이 Alice에게 보내는 통신을 Darth가 엿듣는 과정](/assets/images/network-security/security-fundamentals/figure-01.png)

        공격자가 통신망 사이에 오고 가는 정보들을 탈취하는 행위를 말한다. 탈취한 내용을 분석하여 통신자들의 접속 위치나 신원을 파악하는 등의 행위를 할 수 있다.


    - Active attack

        크게 세 가지 종류가 있는데, 다음과 같은 것들이다.

        ![전송 차단으로 메시지가 수신 측에 도달하지 못하는 과정](/assets/images/network-security/security-fundamentals/figure-02.png)

        송수신 간의 통신을 완전히 차단하는 행위이다.

        ![공격자가 변조한 메시지를 수신 측에 전달하는 과정](/assets/images/network-security/security-fundamentals/figure-03.png)

        송신 측의 메시지를 중간에 변조하여 수신자에게 보내는 행위이다.

        ![공격자가 송신 측을 가장해 위조 메시지를 보내는 과정](/assets/images/network-security/security-fundamentals/figure-04.png)

        송신 측에서 아무것도 보내지 않았음에도 공격자가 송신자인 척하여 수신자에게 메시지를 보내는 것이다.


    특히, 변조와 위조는 공격자가 송신 측인 것으로 위장하여 보내는 것이므로 수신 측은 <u><strong>송신 측이 정말 맞는 지를 검사</strong></u>하는 데이터 출처 인증(Data-Origin Authentication)이 필요하고, 데이터가 유효한 지(<u><strong>변조된 것은 아닌지</strong></u>)를 검사하려면 메시지 인증(Message Authentication)이 필요하다.

- 보안 서비스(Security service) : 정보 전송과 데이터 처리 시스템의 보안 강화를 위한 처리 또는 통신 서비스를 말하며, 다음과 같은 것들이 있다.
    - 인증 : 통신 개체가 그 당사자 인지를 확인하는 것.
        - 개체 인증(Peer Entity Authentication) : 유효한 개체(당사자에게 보내는 것인지 혹은 센서나 봇에게 보내는 것인지)인지를 확인하는 것.
        - 데이터-출처 인증(Data-Origin-Authentication) : 유효한 대상이 보낸 것인 지를 확인하는 것. 앞서 설명한 Active attack의 위조 및 변조에 대응이 되는 보안 서비스이다.

    - 접근 제어 : 자원을 허용된 개체만 사용하도록 하는 것. 다음과 같은 요소들에 대해 접근을 제어할 수 있다.
        - 데이터 : 허가된 사람만 데이터에 접근할 수 있음.
        - 연결 : 데이터 연결은 허가된 사람만 가능하게 함. (교내 WiFi는 학번과 비밀번호를 입력해야 연결이 가능함.)
        - 트래픽-흐름 : 트래픽 모니터링은 허가된 사람만 가능함.

    - 데이터 기밀성

    - 데이터 무결성 : 정보 보안에서 말하는 무결성은 <u><strong>악의적인 공격</strong></u>에 의한 데이터가 항상 유효함을 보장하는 것을 말한다. <u>통신 및 시스템의 문제로 인하여 데이터가 손상되는 것은 정보 보안에서 다루는 무결성이 아니다.</u>

    - 부인 봉쇄 : 송수신을 한 것에 대하여 부인하는 것을 방지한다.
        - 송신(Nonrepudiation, Origin)
        - 수신(Nonrepudiation, Destination)

    - 가용성 서비스 : 인가된 시스템의 자원에 접근 시에 시스템의 성능에 따라 시스템 자원에 접근할 수 있도록 하는 것. (악의적인 공격에도 시스템을 계속 사용할 수 있어야 함을 의미함)

- 보안 메커니즘(Security mechanism) : 보안 공격을 탐지, 예방하고 침해를 복구하는 기술 및 절차를 말하며, 다음과 같은 것들이 존재한다.
    - 암호화(Encipherment)
    - 디지털 서명(Digital Signature)
    - 접근 제어(Access Control)
    - 데이터 무결성(Data Integrity)
    - 인증 교환(Authentication Exchange)
    - 트래픽 패딩(Traffic Padding)
    - 경로 제어(Routing Control)
    - 공증(Notarization)

## 보안 서비스와 보안 메커니즘 간의 관계

![OSI 보안 서비스별로 대응하는 보안 메커니즘을 표시한 표](/assets/images/network-security/security-fundamentals/figure-05.png)

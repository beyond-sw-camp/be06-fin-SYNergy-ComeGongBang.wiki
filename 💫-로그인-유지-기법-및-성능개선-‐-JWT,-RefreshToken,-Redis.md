## 📌 개요
프로젝트를 진행하면서 로그인 유지 기법  으로는 크게 세션 VS 토큰으로 비교 대상군이 되고는 한다.  
이 중에서 컴공방은 세션 방식과 토큰 방식 중 왜 토큰 방식을 택했으며,  
토큰 방식 중 JWT를 선택하게 되면서 얻었던 보안적인 고찰에 대해서 서술하고자 한다.


## 🔍 프로젝트에서 토큰 방식을 택했던 이유
본 프로젝트는 서버를 단일 서버가 아닌 쿠버네티스 환경에 올렸기 때문에,  
쿠버네티스 환경을 통해서 서버의 개수를 자유롭게 오토 스케일링하는 자율성을 가질 수 있었다.  

[시스템 아키텍처](https://github.com/beyond-sw-camp/be06-fin-SYNergy-ComeGongBang/wiki/%F0%9F%93%90-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90)



하지만 세션 방식의 가장 큰 단점이라고 한다면 아래와 같을 것이다.
![image](https://github.com/user-attachments/assets/55f3d85f-f791-4910-8a5d-b054455bf84f)


세션 정보의 가장 큰 단점은

회원이 서버1 에서 로그인 요청을 하고 세션 정보를 공유하게 되었지만 만일 로드밸런서에 의해서 서버2 에게 다음 요청 작업을 부탁하게 되었다면 서버2는 동기화 과정 없이는 세션 정보를 알 수가 없어서 다시 로그인을 해야하는 상황이 발생하게 된다는 점이다.



이에 따라 서버가 세션 정보를 직접 관리하여 로그인을 유지시키는 방법 보다는
클라이언트 측의 토큰에 따라 검증 과정만 거쳐 유지 시키는 것이 나을 것 같다 라는 판단을 하게 되어 아래와 같이 토큰 방식을 채택하였다.

![image](https://github.com/user-attachments/assets/8a177d82-0890-4e63-97d6-74d4c059844b)



토큰의 장점이라고 한다면, 세션과 달리 서버간의 동기화 과정이나, 고정된 서버로 보내는 추가 작업을 해주지 않고, 직접 전달받은 토큰에 의해서만 판단하면 될 것이다.



하지만 서버가 정보를 관리하지 않는다. 라는 것은 편할 수도 있겠지만, 양날의 검 처럼 굉장히 치명적인 단점을 가지고 있다.

문제는 토큰이 탈취 될 경우에 발생된다.



### 🥊 서버는 정상적인 유저의 토큰인지, 해커에게 탈취된 토큰인지 알 수가 없다.

![image](https://github.com/user-attachments/assets/edfe04e6-e91e-4ca2-9cfc-abdbd67bef58)


실제로 토큰 방식에서 가장 큰 문제점으로 삼는 것은 바로 "보안성" 이다.

JWT 특성상 암호화를 건다고는 하지만, 서버의 입장문으로서 작용되는 토큰은 결코 정상 토큰인지, 탈취된 토큰인지 알 수가 없다. 

따라서 반드시 해당 상황에 대처하기 위한 추가적인 작업들이 필요된다.





## 🔨 컴공방의 보안성 강화 방법

시너지팀은 아래와 같은 3가지 방법으로 보안성을 강화시켜보고자 노력하였다.




### 🔨 1차적 보안 : Http Only, Secure 설정
쿠키로 전달하는 과정 중 Http Only , Secure 의 설정을 추가적으로 걸어줌으로서, 쿠키의 보안성을 높일 수 있었다.

![image](https://github.com/user-attachments/assets/06986c96-41ff-4c9c-b98b-677177650501)


해당 옵션들의 효과는 아주 간단히 설명드리자면 다음과 같다.

**1. Http Only** : 해당 옵션은 클라이언트단에서 javascript 로 쿠키를 조작할 수 없다. 따라서 불법적인 접근을 조금이나마 막을 수 있게 되었다.

**2. Secure** : 해당 옵션은 HTTP 가 아닌 HTTPS 에서의 환경에서만 쿠키를 주고받을 수 있게 설정한다. 
즉, HTTP 환경에서는 쿠키가 절대로 세팅 될 수 없기에 SSL 이라는 보안의 힘을 얻어 갈 수 있게 되었다.


### ❓ 하지만, 만일 해커가 1차적인 보안을 뚫고 Access Token 을 탈취 할 경우엔?

1차적인 보안만을 가지고 보안성을 가지기에는 다소 위험성이 높다.

따라서 시너지 팀은, 2차적인 보안을 위해 **Refresh Token 전략**을 도입하게 된다.



### 🔨 2차적 보안 : Refresh Token 추가 전달
![image](https://github.com/user-attachments/assets/b57eca63-b82e-4e33-90c7-b27fb320fe8f)



시너지 팀은, 해커가 1차적인 보안을 뚫고 탈취가 되었을 때에도 대처하기 위해서 2차적인 보안 방법으로 Refresh Token 을 함께 보내는 전략을 채택하였다. 

Refresh Token에 의해서 재발급이 가능하기에, AccessToken의 만료시간을 아주 짧게 설정할 수 있었고,
아래와 같이 Access Token 이 탈취되더라도 오직 30분이라는 시간만 주어지기에 탈취 되어도 위험성을 낮출 수 있게 되었다.

![image](https://github.com/user-attachments/assets/54fb7c6a-e148-42f5-a8b1-a5e431cc44e0)


하지만, Refresh Token을 구현했다면 반드시 불가피한 2차적인 생각이 들어야한다.



### ❓❓ 만약에 Access Token 과 Refresh Token이 둘 다 탈취된다면?





## ❗❗Refresh Token을 전달 할 경우에는 반드시 추가적인 작업이 필요하다!

![image](https://github.com/user-attachments/assets/394d63ae-e668-44f5-9d84-fdf7ae79d50e)


시너지 팀도 RefreshToken 을 구현하면서, 위와 같은 고민을 하게 되었고, 실제로, Refresh Token만 구현하고 아무런 대처를 하지 않는다면, 그저 해커가 더욱 신나게 날 뛸 수 있도록 도와주는 상황이 발생할 수도 있습니다.



따라서 저는 Refresh Token에 대해서도 보안을 강화해주기로 결심하게 됩니다.







💪 Refresh Token 보안 전략 2가지 ( RTR / BlackList ) 



👌첫 번째 전략 : Refresh Token Rotation 이라고 칭하는 RTR 전략
해당 전략을 간략히 설명드리자면, 기존에는 AT(Access Token)가 만료시 AT 만 재갱신을 시켜주었었다면, 이제는 RT(Refresh TOken) 또한 재갱신을 시키는 방법입니다! 



해당 방법의 효과는 다음과 같습니다.

RT 가 재갱신이 될 때 해당 토큰을 DB에 저장을 하고, 이전에 가지고 있던 RT 는 쓸모가 없어지는 것 입니다. 즉, 해커가 가지고 있는 RT 로는 이제 더이상 AT의 재갱신이 불가능합니다. ( 1회용성 RT 라고도 불리웁니다. ) 

if(jwtUtil.isExpired(accessToken)){

    String reIssuedAccessToken = refreshTokenService.reIssueAccessToken(refreshToken);


    ---검증 과정 중략---


    // AccessToken 재갱신
    token = reIssuedAccessToken;
    Cookie cookie = new Cookie("JToken", token);
    cookie.setHttpOnly(true);
    cookie.setSecure(true);
    cookie.setPath("/");
    response.addCookie(cookie);


    // RefreshToken 재갱신
    refreshToken = refreshTokenService.reIssueRefreshToken(refreshToken); //RTR 적용
    Cookie reissuedRefreshToken = new Cookie("RefreshToken", refreshToken);
    reissuedRefreshToken.setHttpOnly(true);
    reissuedRefreshToken.setSecure(true);
    reissuedRefreshToken.setPath("/");
    response.addCookie(reissuedRefreshToken);
}


하지만 해당 RTR 전략도 분명 허점이 존재합니다. 

만일, 사용자가 가장 마지막에 사용한 RT 를 해커가 확보하게 된다면 어떻게 될까요?



가장 마지막에 사용 된 RT 를 해커가 습득한다면, 유저가 다시 로그인이나 만료를 맛보지 않는이상, 해당 무한 갱신의 역할은 해커가 가지게 됩니다. 



따라서 저는 마지막 전략을 세우게 되었습니다.



👌 두 번째 전략 : 로그아웃 BlackList 전략
BlackList 전략은 로그아웃시에, Database 에 아예 블랙리스트로 등록해버리는 전략입니다.


해당 효과는 다음과 같습니다.

유저는 본인의 웹사이트 방문이 모두 끝나면, 로그아웃 요청을 보내게 됩니다. 로그아웃 요청이 들어오게 되면,

AT 와 RT 모두 Database 에 블랙리스트 토큰을 저장시킵니다. 



이말은 즉슨, 이제 해당 토큰은 블랙리스트 이기 때문에, 이후에 들어오는 같은 토큰은 모두 탈취된 토큰으로 간주하겠다. 를 뜻합니다. 이후에 토큰이 들어오게 되면 해당 클라이언트가 가지고 있는 쿠키를 그 즉시 삭제시킬 수 있게됩니다.





JWT 확인 필터

// 1. 쿠키를 통한 요청 받기
if(request.getCookies() != null){
    for(Cookie cookie : request.getCookies()){
        if(cookie.getName().equals("JToken")){
            accessToken = cookie.getValue();
        }
        if (cookie.getName().equals("RefreshToken")) {
            refreshToken = cookie.getValue();
        }
    }
}


// 2. 블랙리스트에 등록되어 있으면 불법 토큰으로 판단
    if(blackListTokenService.checkBlackList(accessToken,refreshToken)){
        System.out.println("블랙리스트 토큰");

        // 불법 쿠키 삭제
        Cookie deleteAccessTokenCookie = new Cookie("JToken", null);
        deleteAccessTokenCookie.setMaxAge(0);
        deleteAccessTokenCookie.setPath("/");
        response.addCookie(deleteAccessTokenCookie);

        Cookie deleteRefreshTokenCookie = new Cookie("RefreshToken", null);
        deleteRefreshTokenCookie.setMaxAge(0);
        deleteRefreshTokenCookie.setPath("/");
        response.addCookie(deleteRefreshTokenCookie);

       ---중략---
    }


BlackList 탐색 서비스

public class BlackListTokenService {

    private final BlackListTokenRepository blackListTokenRepository;

    public boolean checkBlackList(String accessToken, String refreshToken){
        boolean existAccess = false;
        boolean existRefresh = false;
        if(accessToken != null){
            existAccess = blackListTokenRepository.existsByToken(accessToken);
        }
        if(refreshToken != null){
            existRefresh = blackListTokenRepository.existsByToken(refreshToken);
        }

        if(existAccess || existRefresh){
            return true;
        }
        return false;
    }
}


이로써 다양한 보안과정을 통해서 Token에 보안성을 강화 시켜줄 수 있었습니다.



하지만 하면 할수록 이럴꺼면 세션방식을 ㅆ





😂 RDB 에서 Cache DB 로 옮기는 과정이 필요할 것
보안을 높이면 높일수록, 검증 과정이 많아져서, DB에 대해서 부하가 굉장히 늘어나게 된 것을 프로젝트를 진행하며 알게되었습니다.




매 요청마다 blackList 조회는 일어나야 할 것이며, JWT 에 대해서도 수많은 검증이 일어나야합니다. 

또한 매 로그아웃 요청마다 DB안에 2개의 데이터도 고정적으로 쌓이게 되어 주기적으로 삭제 시켜주는 작업까지 필요하게 됩니다.






따라서 보안을 높인 Refresh Token 전략을 가져가기 위해서 Redis 를 도입하고자 합니다! 

Cache DB의 특성상 빠른 조회 및 주기적인 초기화도 가능하니 적합하다고 판단이 되고 있습니다.



조만간 Redis 를 도입하여 더욱 더 안정화된 서비스를 위해 노력 해야겠습니다💪😢



## 💫 로그인 블랙리스트 성능개선

### Token방식과 블랙리스트방식 적용
컴공방 프로젝트는 공방과 사용자 사이의 연결을 위해 탄생한 쇼핑몰 애플리케이션이다. 사용자가 본인을 인증하는 것은 필수기 때문에 인증되지 않은 사용자가 프로그램에 접근해 데이터 훼손을 하는 경우나 개인정보보호를 위해서라도 사용자의 신원확인과 권한설정은 반드시 필요하다. 사용자인증인가는 시스템의 보안과 신뢰를 유지하기 한 첫번째 관문이므로 중요한 역할이라고 볼 수 있다. <br>
서버와 클라이언트간의 리소스를 일관되게 주고받는 Restful API환경에서는 서버가 인증상태를 저장하지 않는 방식을 의미하는 Stateless인증방식을 사용한다. stateless 인증방식을 사용함으로써 인증상태를 세션에 저장하지 않고도 매요청마다 클라이언트를 검증할 수 있으며, 추가적인 메모리자원이 필요하지 않기 때문에 성능을 높일 수 있다는 장점을 가진다. 또한 각 요청이 독립적으로 처리되어야하는 무상태성원칙에 부합한다. <br>

우리 프로젝트는 클라이언트측에 정보를 저장하는 쿠키방식, 서버측에 정보를 저장하는 세션방식, 클라이언트와 서버가 정보를 주고받을 때 사용하는 토큰 방식 중에서 서버의 부하를 줄이고, 추가적인 서버의 요청없이 인증과 권한을 확인할 수 있도록 토큰방식을 선택했다. 하지만, 토큰을 매요청마다 전송하기 때문에 토큰이 유출되었을때 보안이 취약하고, 서버가 상태를 저장하지 않으므로 실시간으로 무효화하기 어렵다는 단점이 발생하게 된다. 이를 보완하기 위해서 accessToken을 갱신할때 refreshToken도 같이 갱신시켜 refreshToken을 일회성으로 만들고, 이마저도 해커가 refreshToken을 탈취했을 경우에 대비해 토큰 블랙리스트 개념을 추가로 도입하게 되었다.<br>

RTR(Refresh Token Rotation)방식은 사용자가 더이상 프로그램을 사용하지 않아 로그인을 시도하지 않을때, 해커가 탈취한 token으로 로그인이 가능해지는 보안적 문제가 생긴다. 따라서 로그아웃된 accessToken과 refreshToken을 블랙리스트에 저장하고, 요청이 들어왔을때, 해당 토큰이 블랙리스트에 있는 accessToken과 refreshToken이 존재하는지 아닌지 확인 후 존재한다면 불법토큰으로 판단해 요청이 들어온 토큰값을 삭제시킨다. 


***


### Redis 적용

![image](https://github.com/user-attachments/assets/6e6c49af-59b7-4292-a5ac-06712e182ce6)


그러나 블랙리스트의 가장 큰 단점은 로그아웃한 모든 토큰을 db에 저장시킨다는 점이다. 위의 이미지를 봐보자. 서비스를 이용하는 유저 중 로그아웃하는 유저가 550명일 때만 하더라도 블랙리스트에 1142개의 토큰이 삭제되지 않고 계속 저장되는 것을 볼 수 있다. 만약 로그아웃하는 유저가 만명, 10만명이라면 DB에 저장되는 토큰은 상상 이상일 것이다. 이를 개선하기 위해서 Redis를 적용해 토큰의 만료시간을 설정하고, 해당 만료시간이 지나면 자동으로 토큰을 삭제해주도록 하면 DB관리가 훨씬 수월해질 수 있다.

Redis는 In-memory방식이므로 디스크가 아닌 메모리에 저장되기 때문에 데이터를 조회할때 속도가 빠르고, TTL설정으로 인해 만료된 토큰을 자동삭제해 DB의 부하를 줄일 수 있어 성능개선에 적용하기로 결정했다. 

<br>
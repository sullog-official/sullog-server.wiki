# accesstoken, refreshtoken 발급방법
1. 아무 브라우져에서 [이 url](https://www.notion.so/shinwonse/oauth-flow-b274d1433115458e9ef3fe78ff3f2ac5#145e0cff5bb74f739ea94b7494f268d1) 요청
2. 네트워크 탭에서 인가코드 확인 (참고: 인가코드는 1회용이므로, 여러번 테스트하고 싶을 경우 이 절차를 새로 수행해야 함)
<img width="665" alt="image" src="https://user-images.githubusercontent.com/48347010/229276368-29ed3555-66c2-448f-bce7-cc33cd0d4c00.png">

3. {sullog alpha server host}/kakao?code={인가코드} 요청
4. 헤더에서 accesstoken(Authorization 필드), refresh token(Refresh 필드) 조회

<details>
<summary>deprecated </summary>
1. http://localhost:8877/oauth2/authorization/kakao 로 요청

    ![image](https://user-images.githubusercontent.com/48347010/222501170-3e3f65a8-623c-4fe2-a5a6-3f9321ee7111.png)

1. 302 redirect되면서, 자동으로 카카오 로그인 페이지 넘어감
1. 카카오 계정 로그인하기 -> 카카오 인증서버에서 인가코드 발급해줌
1. 인가코드 기반으로 토큰 조회
    - 네트워크탭으로 보면 이런 url이 호출되어 있음
    - https://kauth.kakao.com/oauth/authorize?response_type=code&client_id={client_id}&scope=profile_nickname%20account_email&state={state}&redirect_uri={redirect_uri}
1. 카카오 인증서버에서 redirect url 호출함. redirect url의 역할은 토큰기반으로 카카오 서버에서 사용자 데이터 조회해서, 술로그 자체적인 jwt 생성해서 반환
    - 네트워크탭으로 보면 아래 url이 호출되어 있음
    - 요청: {redirect_uri}?code={code}&state={state}
    - 응답: accesstoken, refreshtoken 바디에 실어서 반환

         ![image](https://user-images.githubusercontent.com/48347010/222503033-e739d11d-0486-4579-8a24-ff32ab207660.png)

결론: jwt토큰을 얻기위해서 셀프로 할 일은 1번밖에 없음! 자동으로 나오는 카카오 로그인 성공하면, jwt토큰 발급화면이 나옴
</details>


<h2><code>pip install TwitchDev</code></h2>
pip install TwitchDev 명령어를 이용하여 TwitchDev 를 설치할 수 있습니다.<br>
아직 초기 개발버전이라 일단 앱토큰을 이용하는 API 까지만 구현했습니다.<br>

<br><h2><code>TwitchAUTH = TwitchDev.AUTH()</code></h2>
트위치 인증과 관련된 클래스 입니다.<br>
* <code>OAuthClientCredentialsFlow(client_id, client_secret, scope=None)</code> : 앱토큰을 요청합니다.<br>
* <code>RefreshingAccessTokens(client_id, client_secret, refresh_token, scope=None)</code> : 토큰을 리프레쉬 합니다.<br>
* <code>message</code> : message<br>
* <code>message</code> : message<br>
* <code>message</code> : message<br>
* <code>message</code> : message<br>
* <code>message</code> : message<br>


<br><h2><code>TwitchAPI = TwitchDev.API(token='', client_id='',client_secret='')</code></h2>
트위치 API와 관련된 클래스 입니다.<br>

<br><h2><code>TwitchGQL = TwitchDev.GQL()</code></h2>
트위치 GQL API 와 관련된 클래스 입니다.<br>

<br><h2><code>TwitchTMI = TwitchDev.TMI()</code></h2>
트위치 TMI API 와 관련된 클래스 입니다.<br>

<br><h2><code>TwitchIVR = TwitchDev.IVR()</code></h2>
트위치 IVR API 와 관련된 클래스 입니다.<br>

<br><h2><code>TwitchETC = TwitchDev.ETC()</code></h2>
그외 트위치 관련된 클래스 입니다.<br>

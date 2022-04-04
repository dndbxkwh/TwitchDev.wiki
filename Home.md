<h2><code>pip install TwitchDev</code></h2>
pip install TwitchDev 명령어를 이용하여 TwitchDev 를 설치할 수 있습니다.<br>
아직 초기 개발버전이라 일단 앱토큰을 이용하는 API 까지만 구현했습니다.<br>

<br><h2><code>TwitchAUTH = TwitchDev.AUTH()</code></h2>
트위치 인증과 관련된 클래스 입니다.<br>
* <code>OAuthClientCredentialsFlow(self, client_id, client_secret, scope=None)</code> : 앱토큰을 요청합니다.<br>
* <code>RefreshingAccessTokens(self, client_id, client_secret, refresh_token, scope=None)</code> : 토큰을 리프레쉬 합니다.<br>
* <code>RevokingAccessTokens(self, client_id, token)</code> : 토큰을 제거합니다.<br>
* <code>ValidatingRequests(self, token)</code> : 토큰을 검증합니다.<br>
* <code>UserInfo(self, token)</code> : 토큰의 유저 정보를 확인합니다.<br>
* <code>delete_token(self, token)</code> : 토큰을 제거합니다. (토큰을 검증하여 얻은 클라이언트id로 토큰을 제거합니다.)<br>
* <code>message</code> : message<br>

<br><h2><code>TwitchAPI = TwitchDev.API(token='', client_id='',client_secret='')</code></h2>
트위치 API와 관련된 클래스 입니다.<br>
* <code>message</code> : message<br>
* <code>message</code> : message<br>
* <code>message</code> : message<br>

<br><h2><code>TwitchGQL = TwitchDev.GQL()</code></h2>
트위치 GQL API 와 관련된 클래스 입니다.<br>
* <code>PlaybackAccessToken(self, login="", vodID="")</code> : PlaybackAccessToken 을 발급합니다. (GQL)<br>
* <code>StreamPlayback(self, login)</code> : PlaybackAccessToken 을 발급하여 생방송 m3u8을 가져옵니다. (->text)<br>
* <code>VideoPlayback(self ,vodID)</code> : PlaybackAccessToken 을 발급하여 다시보기 m3u8을 가져옵니다. (->text)<br>
* <code>HomeTrackQuery(self,login)</code> : HomeTrackQuery 정보를 가져옵니다. (GQL)<br>
* <code>Comments(self, vodID, content_offset_seconds=None, cursor=None)</code> : 다시보기에서 채팅을 가져옵니다.<br>
* <code>regex_m3u8(self, Playback)</code> : Playback 으로 m3u8 목록을 추출합니다.<br>

<br><h2><code>TwitchTMI = TwitchDev.TMI()</code></h2>
트위치 TMI API 와 관련된 클래스 입니다.<br>
* <code>User(self, channel)</code> : 채널에 참여하고있는 유저 목록을 가져옵니다.<br>
* <code>Chatters(self, channel)</code> : 채널에 참여하고 있는 유저수를 가져옵니다.<br>
* <code>Servers(self)</code> : 트위치 IRC 서버 목록을 가져옵니다.<br>

<br><h2><code>TwitchIVR = TwitchDev.IVR()</code></h2>
트위치 IVR API 와 관련된 클래스 입니다.<br>
* <code>BitEmoteLookup(self, channel)</code> : 비트 이모티콘을 가져옵니다.<br>
* <code>ChatDelayCheck(self, username, raw=None)</code> : 채팅 딜레이를 확인합니다.<br>
* <code>EmoteLookup(self, emote, id=None)</code> : 이모티콘을 조회합니다.<br>
* <code>EmoteSetLookup(self, setid)</code> : 이모티콘 세트를 조회합니다.<br>
* <code>BulkEmotesetLookup(self, set_id)</code> : 이모티콘 세트를 조회합니다.<br>
* <code>LowLatencyCheck(self, username, raw=None)</code> : 낮은 딜레이 설정을 조회합니다.<br>
* <code>ModVIPLookup(self, channel)</code> : 매니저와 VIP를 조회합니다.<br>
* <code>GetUserData(self, username, id=None, skipCache=None)</code> : 유저 데이터를 조회합니다.<br>
* <code>StreamScheduleLookup(self, channel)</code> : 스트림 스케줄을 조회합니다.<br>
* <code>SubageLookup(self, username, channel)</code> : 구독 상태를 확인합니다.<br>

<br><h2><code>TwitchETC = TwitchDev.ETC()</code></h2>
그외 트위치 관련된 클래스 입니다.<br>
* <code>vod_544146_workers_dev(self, vodID)</code> : vod의 m3u8 목록을 가져옵니다. (->list) (https://vod.544146.workers.dev/{vodID})<br>

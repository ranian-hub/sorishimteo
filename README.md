# 소리쉼터 원격 설정

소리쉼터 앱들이 켜질 때 읽는 설정 파일입니다. 파일을 고쳐 main에 올리면
몇 분 안에(GitHub 캐시 최대 5분) 모든 사용자 앱에 반영됩니다. 앱을 다시 배포할 필요가 없습니다.

| 파일 | 앱 |
|---|---|
| `pink_noise.json` | 소리쉼터 핑크노이즈 (com.sorishimteo.pinknoise) |
| `white_noise.json` | 소리쉼터 화이트노이즈 (예정) |

개인정보처리방침: `privacy.md` (소리쉼터 앱), `guest-counter-privacy.md` (손님 카운터), `fitpick-privacy.md` (핏픽, https://ranian-hub.github.io/sorishimteo/fitpick-privacy.html)

## 항목

- `android.latestVersion` / `ios.latestVersion`: 사용자 앱이 이보다 낮으면 "새 버전이 있어요" 안내 (버전마다 한 번, 닫을 수 있음)
- `minVersion`: 이보다 낮으면 업데이트 전까지 앱을 쓸 수 없게 막음. 심각한 오류가 있을 때만 올리세요
- `storeUrl`: "업데이트" 버튼이 여는 스토어 주소
- `ads.enabled`: 광고 전체 켜기/끄기
- `ads.interstitialEveryNPlays`: 재생 몇 번마다 전면광고 (0이면 끔)
- `ads.android.banner` 등: 광고 단위 ID 교체 (AdMob 앱 ID는 바꿀 수 없음)
- `notice.text`: 첫 화면 공지 한 줄. `notice.id`를 새 값으로 바꾸면 이전에 닫은 사람에게도 다시 보임. 비우면 공지 없음
- `notice.url`: 공지를 누르면 열 주소 (없으면 null)

## 새 버전을 냈을 때

1. 스토어에 새 버전(예: 1.0.1)이 올라간 것을 확인
2. `latestVersion`을 `"1.0.1"`로 수정
3. 꼭 업데이트해야 하는 경우에만 `minVersion`도 올림

JSON 문법이 틀리면 앱은 마지막으로 받은 설정을 계속 씁니다.

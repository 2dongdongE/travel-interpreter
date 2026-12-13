# 여행 통역 (Travel Interpreter)

말하면 상대 언어로 크게 보여 주고, 소리로도 읽어 주는 여행용 통역 페이지입니다.
설치도 로그인도 필요 없이 **휴대폰 크롬**에서 링크만 열면 바로 씁니다.

- 주소: <https://2dongdonge.github.io/travel-interpreter/>

## 쓰는 법

1. 상대가 쓰는 말을 고릅니다. (영어 / 일본어 / 중국어 / 한국어, 기본 영어)
2. 아래 **시작** 을 누르고 마이크를 허용합니다.
3. 말하면 화면 가운데에 듣는 중인 말이 흐르고, 문장이 끝나면 상대 언어로 크게 바뀌며 읽어 줍니다.
4. 계속 이어서 들으므로, 말할 때마다 다시 누를 필요가 없습니다. 그만둘 때 **멈춤** 을 누릅니다.
5. 상대가 하는 말을 알아들을 때는 ⇄ 로 방향을 뒤집습니다. (예: 나 영어 → 상대 한국어)
6. 마이크를 쓸 수 없을 때는 **직접 입력** 을 열어 키보드로 써도 같은 방식으로 통역됩니다.

최근 통역 10쌍은 이 기기 브라우저에만 조용히 남습니다. 서버로 보내지 않습니다.

## 어떻게 동작하나

| 부분 | 쓰는 것 |
| --- | --- |
| 음성 인식 | 브라우저 `SpeechRecognition` (`webkitSpeechRecognition`), 연속 인식 + 중간 결과 |
| 번역 | [MyMemory](https://mymemory.translated.net/) 공개 API (`api.mymemory.translated.net/get`) |
| 읽어 주기 | `speechSynthesis` (`SpeechSynthesisUtterance`) |
| 화면 꺼짐 방지 | `navigator.wakeLock` (지원하는 브라우저에서만) |

- 빌드 도구 없이 정적 파일만 있습니다. `index.html` 하나가 전부이고, `manifest.webmanifest` 로 홈 화면에 추가하면 앱처럼 열립니다.
- 글꼴은 Google Fonts(Jua, Barlow Condensed)와 jsDelivr(Pretendard)에서 불러오며, 막히면 기기 기본 글꼴로 자연스럽게 보입니다.
- MyMemory 무료 사용량은 IP 기준이라, 하루 한도를 넘기면 화면에 "오늘 번역 한도를 넘었어요"라는 짧은 안내만 뜹니다. 다음 날 다시 됩니다.
- 음성 인식은 크롬(안드로이드·데스크톱) 기준으로 만들었습니다. 사파리·파이어폭스처럼 인식이 없는 브라우저에서는 직접 입력 모드로 안내합니다.

## 직접 고쳐서 쓰기

파일 세 개(`index.html`, `manifest.webmanifest`, `README.md`)뿐이라, 내려받아 아무 정적 서버로 열어도 됩니다. 마이크 권한 때문에 `https` 또는 `localhost` 에서 열어야 합니다.

GitHub Pages 설정: **Settings → Pages → Source: Deploy from a branch → main / (root)**.

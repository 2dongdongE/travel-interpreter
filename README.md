# 여행 통역 (Travel Interpreter) · 제미나이 라이브

제미나이 라이브(Gemini Live API)로 **상대 말을 1~2초 만에 한국어 음성·자막으로 통역**하고,
**카메라로 비춘 것을 두고 AI와 한국어로 대화**하는 여행용 페이지입니다.
설치도 로그인도 필요 없이 **휴대폰 크롬**에서 링크만 열면 바로 씁니다.

- 주소: <https://2dongdonge.github.io/travel-interpreter/>

## 준비: 제미나이 키 (한 번만)

1. 상단 오른쪽 **키 없음** 배지를 누릅니다.
2. [Google AI Studio](https://aistudio.google.com/apikey)에서 만든 키를 붙여 넣고 **저장**.
   - 결제 등급이 아니어도 되는 **무료 등급 키**로 동작합니다.
3. 키는 이 브라우저 `localStorage`(`tr.gemini_key`)에만 남고 어디로도 보내지 않습니다.
   (비밀번호 마스킹 · 보기 토글 · 키 삭제 버튼 있음)

## 쓰는 법

상단 탭 세 가지 중 하나를 고르고 아래 **시작**을 누릅니다. 마이크(카메라 AI는 카메라까지)를 허용해 주세요.

| 탭 | 하는 일 | 모델 |
| --- | --- | --- |
| **듣기 통역** | 상대가 영어·일본어·중국어·태국어 등 어떤 말을 해도 자동 감지해 한국어 음성과 자막으로 바로 통역. 내가 한국어로 말하면 조용히 넘어갑니다. | `gemini-4-live-translate` |
| **양방향 대화** | ⇄ 버튼 없이 서로 번갈아 말해도 알아서 언어를 가려 통역. 상대 언어(영어/일본어/중국어/자유)를 골라 두면 더 정확합니다. | `gemini-4-live` + systemInstruction |
| **카메라 AI** | 후면 카메라로 메뉴판·간판·물건을 비추고 한국어로 물으면, 화면을 보고 한국어 짧은 문장으로 답합니다. 1초에 1장(JPEG 640px, 품질 0.6)을 보냅니다. | `gemini-4-live` |

- 화면 가운데 큰 글씨가 통역/답이고, 그 위 작은 글씨가 실제로 들린 말입니다.
- **다시 읽기**로 마지막 문장을 기기 음성으로 다시 들을 수 있습니다.
- 최근 통역 10쌍은 이 기기 브라우저에만 남습니다. 서버로 보내지 않습니다.
- 그만둘 때 **멈춤**. 마이크·카메라·오디오가 모두 정리되고 연결이 닫힙니다.

## 키 없이: 직접 입력

**직접 입력**을 열면 짧은 문장을 [MyMemory](https://mymemory.translated.net/)로 번역합니다(영어/일본어/중국어/한국어).
마이크를 못 쓰거나 키가 없을 때의 보조 수단입니다.

## 어떻게 동작하나

| 부분 | 쓰는 것 |
| --- | --- |
| 실시간 통역·대화 | Gemini Live API WebSocket `BidiGenerateContent` (`wss://generativelanguage.googleapis.com/ws/...`) |
| 마이크 → 서버 | `getUserMedia`(에코캔슬·노이즈·자동게인) → `AudioWorklet`(실패 시 `ScriptProcessor`) → 16kHz 16bit mono PCM, 100ms(1600샘플)마다 base64 |
| 서버 → 스피커 | 24kHz 16bit mono PCM 을 `AudioContext` 로 `nextStartTime` 순차 스케줄 재생, `interrupted` 면 즉시 중단 |
| 카메라 | `getUserMedia({ video: { facingMode: 'environment' } })` → `<video>` 프리뷰 + 1fps canvas JPEG |
| 자막 | `serverContent.inputTranscription` / `outputTranscription`, `turnComplete` 마다 기록 저장 |
| 화면 꺼짐 방지 | `navigator.wakeLock` (지원하는 브라우저에서만) |

- 세션 수명: 대화 세션은 약 10분, 통역 세션은 최대 60분. 서버가 `goAway` 를 보내거나 연결이 끊기면
  자동으로 새 연결을 열어 이어 갑니다(그 사이 대화 맥락은 초기화).
- 120초 동안 아무것도 보내지 않으면 서버가 닫습니다(코드 1008). 스트리밍 중에는 해당 없음.
- 키가 틀리거나 무료 한도를 넘으면 화면에 이유가 뜨고 멈춥니다.
- 빌드 도구 없이 정적 파일만 있습니다. `manifest.webmanifest` 로 홈 화면에 추가하면 앱처럼 열립니다.
- 글꼴은 Google Fonts(Jua, Barlow Condensed)와 jsDelivr(Pretendard)에서 불러오며, 막히면 기기 기본 글꼴로 보입니다.
- 안드로이드 크롬 기준으로 만들었습니다. 마이크·오디오 처리가 없는 브라우저에서는 직접 입력만 됩니다.

## 직접 고쳐서 쓰기

파일 세 개(`index.html`, `manifest.webmanifest`, `README.md`)뿐이라, 내려받아 아무 정적 서버로 열어도 됩니다.
마이크·카메라 권한 때문에 `https` 또는 `localhost` 에서 열어야 합니다.

GitHub Pages 설정: **Settings → Pages → Source: Deploy from a branch → main / (root)**.

# Telegram Threat Monitor

공개 CTI·데이터 유출 Telegram 채널을 상시 모니터링하고, **한국 관련 게시물만 골라 Discord로 알림**을 보내는 Python 도구입니다.
화이트햇 스쿨 다크웹 프로젝트에서 유출 주장을 빠르게 확인하기 위해 개발했습니다.

```
Telegram 채널 ──▶ 새 메시지 수신 ──▶ 한국 관련 판별 (3단계) ──▶ Discord 알림
   (Telethon)          │                                         │
                       └──────── SQLite: 처리 위치·중복 방지 ◀────┘
```

## 주요 기능

| 기능 | 설명 |
|---|---|
| 실시간 모니터링 | Telethon(MTProto)으로 지정 채널의 새 메시지를 이벤트로 수신 |
| 3단계 한국 관련 판별 | ① 키워드·국가명·`.kr` 도메인 규칙 → ② DART 기업 목록 대조 → ③ Gemini로 기업 본사 국가 판별 |
| 누락·중복 방지 | 채널별 마지막 처리 ID와 메시지별 처리 결과를 SQLite에 기록해, 프로그램이 꺼져 있던 동안의 게시물도 순서대로 처리하고 중복 알림을 막음 |
| 메시지 수집 | 채널 메시지를 기간·개수 기준으로 JSON 수집 (`collect_messages.py`), 분석 보고서 작성 기준 문서화 |
| 상시 운영 | AWS EC2(Ubuntu)에서 `systemd` 서비스로 실행, 장애 시 자동 재시작 |

## 판별 방식

1. **규칙 기반**: 한국어·영문 국가명, 주요 도시명, `Korea`/`KR`/`KOR`, `.kr` 계열 도메인을 탐지합니다. 단어 안에 우연히 포함된 `kr`은 제외합니다.
2. **DART 기업명 대조**: 금융감독원 DART 기업 목록을 SQLite에 내려받아 7일간 재사용합니다.
3. **Gemini 판별**: 앞 단계에서 결론이 나지 않으면 기업의 본사 국가만 짧게 묻습니다. 결과는 회사명별로 캐시합니다.

외부 LLM으로 데이터가 나가는 것을 최소화하기 위해, 기업명이 추출되면 **이름만** 보내고, 추출되지 않으면 이메일·IP·긴 토큰을 마스킹한 본문 최대 1,200자만 보냅니다.

## 구조

| 파일 | 역할 |
|---|---|
| `korea_alert_monitor.py` | 모니터 본체: 채널 구독, 따라잡기(catch-up), Discord 전송 |
| `company_country_classifier.py` | 3단계 판별기, DART·Gemini 연동과 캐시 |
| `collect_messages.py` | 채널 메시지 JSON 수집 (기간·개수 지정) |
| `list_channels.py` | 로그인한 계정의 채널 목록 확인 |
| `setup_config.py`, `local_config.py` | `.env` 설정 생성 및 로드 |
| `deploy/` | EC2 설치 스크립트, `systemd` 유닛 |
| `test_monitor_ordering.py` | 메시지 처리 순서·중복 방지 단위 테스트 |
| `test_classifier.py` | 판별 3단계 동작 확인 |

## 실행

```bash
python -m pip install -r requirements.txt
python setup_config.py --hidden   # API 키를 .env에 저장 (Git 제외)
python test.py                    # Telegram 최초 로그인 (QR)
python korea_alert_monitor.py     # 모니터 시작
```

- Discord 웹훅만 시험: `python korea_alert_monitor.py --test-alert`
- 채널 지정: `python korea_alert_monitor.py --channels <username> <username>`
- 첫 실행에서는 현재 최신 메시지 위치만 기록하고 과거 게시물은 보내지 않습니다.

필요한 환경변수: `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `DISCORD_WEBHOOK_URL`, `DART_API_KEY`, `GEMINI_API_KEY`

자세한 내용: [로그인](TELEGRAM_LOGIN_GUIDE.md) · [모니터 설정](KOREA_ALERT_MONITOR_GUIDE.md) · [AWS 배포](AWS_DEPLOY.md) · [수집·보고서 작성 기준](TELEGRAM_CHANNEL_ANALYZER_GUIDE.md)

## 보안·운영 고려사항

- API 키, 웹훅 URL, Telegram 세션 파일, DB는 저장소에 올리지 않습니다 (`.env`, `*.session`, `alert_monitor.db`는 `.gitignore` 처리).
- `systemd` 유닛에 `NoNewPrivileges`, `PrivateTmp`를 적용했습니다.
- 공개 채널이나 정당하게 가입한 채널만 수집합니다. 수집한 원문과 보고서는 저장소에 포함하지 않습니다.

## 기술 스택

Python · Telethon · SQLite · Discord Webhook · DART Open API · Gemini API · AWS EC2 · systemd

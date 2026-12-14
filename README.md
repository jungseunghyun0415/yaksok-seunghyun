# 약속 (yaksok)

**복약 일정 관리와 AI 기반 의약품 정보 안내 서비스.**
정해진 시간에 Discord로 복용 알림을 보내고, 병용금기(DUR) 데이터를 근거로 쉬운 말의 안내문을 함께 전달합니다.

- Repository: https://github.com/jungseunghyun0415/yaksok-seunghyun
- Author: 정승현 ([@jungseunghyun0415](https://github.com/jungseunghyun0415))

---

## 1. 프로젝트 개요

### 문제 정의
| 문제 | 설명 |
|---|---|
| 복용 누락 | 약·영양제를 정해진 시간에 먹는 것을 자주 잊는다 |
| 정보 접근성 | 함께 먹으면 안 되는 약, 올바른 복용법을 알기 어렵다 |
| 가독성 | 의약품 설명서는 글씨가 작고 전문 용어가 많다 |

### 해결 방식
복약 일정을 한곳에서 관리하고, 복용 시간에 맞춰 알림을 보내며, 약 정보는 검색 또는 사진으로 쉽게 조회할 수 있게 했습니다.

### 주요 기능
| 기능 | 설명 |
|---|---|
| 복약 일정 설정 | 달력에서 날짜를 선택해 약, 복용 기간(시작~종료), 하루 횟수와 시간을 설정 |
| 자동 알림 | GitHub Actions가 30분마다 실행되어 복용 시간이 된 약을 Discord로 발송 (별도 서버 불필요) |
| 약 검색 | 제품명·성분으로 검색(오타 허용), AI가 약 데이터에 근거한 사실만 쉬운 말로 설명 |
| 사진 인식 | 포장지 사진에서 AI는 **제품명만** 판독하고, 약 정보는 데이터에서 조회한 뒤 사용자가 확인 |
| 병용금기 조회 | 공공데이터포털 DUR API로 병용금기를 조회해 안내문에 반영 |

### 설계 원칙: 환각 방지와 장애 허용
- **데이터 우선, AI는 설명만**: 약 정보와 병용금기는 데이터로 확인하고, AI는 확인된 내용을 풀어 쓰는 역할로 제한했습니다.
- **사진 인식 이중 확인**: AI가 읽은 이름으로 데이터(CSV)를 다시 조회하고, 사용자가 맞는 약인지 확인한 뒤에만 안내합니다.
- **장애 허용(fault tolerance)**: AI 호출이나 DUR 조회가 실패해도 알림 자체는 대체 문구로 발송됩니다.

### 시스템 흐름
```
[자동 알림]
 일정 저장(GUI) → data/medicines.json → GitHub Actions(30분 주기)
   → 복용 시간 판단 → 약 데이터·DUR 조회 → AI 안내문 생성 → Discord 발송

[사진 인식]
 사진 입력 → AI가 제품명 판독 → 사용자 확인 → 약 데이터(CSV) 조회 → AI 쉬운 설명
```

---

## 2. 실행 방법

### 요구 사항
Python 3.12 이상, Git

### 설치
```bash
git clone https://github.com/jungseunghyun0415/yaksok-seunghyun.git
cd yaksok-seunghyun
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
python -m pip install -r gui/requirements.txt
```

### 환경 변수 (`.env`)
프로젝트 폴더에 `.env` 파일을 만들어 아래 값을 입력합니다. 키는 코드에 포함하지 않습니다.
```
GEMINI_API_KEY=<Gemini API 키>
DATA_GO_KR_KEY=<공공데이터포털 DUR API 키>
DISCORD_WEBHOOK_URL=<Discord 웹훅 주소>
```

### 실행
```bash
python src/main.py            # GUI 실행 (일정 설정, 약 검색, 사진 인식)
python src/main.py --notify   # 알림 처리만 실행 (GitHub Actions와 동일한 동작)
```

### 테스트
| 방법 | 설명 |
|---|---|
| `TEST_MODE=true` | 시간과 무관하게 등록된 약을 모두 발송 |
| `TEST_MODE=true DRY_RUN=true` | 실제 발송 없이 출력만 확인 |
| GitHub Actions | Actions → `notify` → Run workflow (`test_mode` 체크) → Discord 채널 확인 |

로그인 계정(id/pass)은 필요하지 않으며, 검색 테스트 예시는 `타이레놀`입니다.
GitHub Actions에는 `GEMINI_API_KEY`, `DISCORD_WEBHOOK_URL`, DUR 조회용 키를 Repository Secrets로 등록해야 합니다.

---

## 3. 담당 영역과 핵심 구현

시스템 통합, 자동 실행 환경(GitHub Actions), 데스크톱 GUI를 담당했습니다. 그중 핵심은 통합 진입점 `src/main.py`입니다.

### 3.1 중복과 누락이 없는 알림 시간 판단 — `due_time()`
GitHub Actions의 cron은 정각에 시작된다는 보장이 없고 지연될 수 있습니다. 이를 전제로 "복용 시각 이후 `WINDOW_MIN`(30분) 이내이면 발송"하는 시간 창(window) 방식을 설계했습니다.

```python
WINDOW_MIN = 30   # cron 간격과 동일하게 유지

for day_offset in (0, -1):                       # 자정 직후 실행도 전날 밤 시각 확인
    scheduled = (now + timedelta(days=day_offset)).replace(hour=hh, minute=mm, ...)
    if timedelta(0) <= now - scheduled < timedelta(minutes=WINDOW_MIN) and in_period(med, scheduled.date()):
        return t
```
- 창 크기를 cron 간격과 같게 두어 **같은 알림이 두 번 발송되지 않고**, 실행이 다소 늦어져도 **누락되지 않습니다**.
- 복용 기간(시작일~종료일) 검사를 함께 수행합니다.

### 3.2 장애 허용 발송 로직 — `process()` / `notify()`
- AI 안내문 생성에서 예외가 발생하면 기본 안내 문구로 대체해 알림을 보냅니다.
- 알림 채널이 여러 개일 때 일부 채널만 실패해도 나머지로 발송하고, 전부 실패했을 때만 오류를 발생시켜 Actions 실행이 실패로 표시되도록 했습니다.

### 3.3 모듈 통합과 대체 경로
개별 모듈(약 데이터, DUR 연동, AI 안내문, Discord 알림)을 하나의 흐름으로 연결했습니다. DUR 연동 모듈을 우선 사용하되, 불러올 수 없으면 기본 AI 안내문 모듈로 자동 대체합니다(`try/except import`). DUR 키가 없거나 조회가 실패하면 "조회된 데이터 없음" 문구로 진행해 서비스가 중단되지 않습니다.

### 3.4 GitHub Actions 자동화 — `.github/workflows/notify.yml`
- `*/30 * * * *` 스케줄 + 수동 실행(`workflow_dispatch`, `test_mode` 입력)
- `concurrency` 설정으로 중복 실행 방지, `timeout-minutes`로 무한 실행 방지
- 민감 정보는 Repository Secrets로만 주입

### 3.5 GUI — `gui/yaksok_gui.py`
CustomTkinter 기반으로 달력, 복용 기간·횟수·시간 설정, 약 검색, 사진 인식 화면을 구현했습니다. GUI도 `main.py`의 `process()`를 그대로 호출하므로 화면과 자동 알림의 동작이 일치합니다.

---

## 4. 회고와 향후 개선

### 느낀 점
- **통합의 어려움**: 모듈을 합칠 때 폴더 구조, 실행 경로, 모듈 이름 차이로 오류가 반복되었고, 원인을 하나씩 추적하며 경로 처리와 대체 경로(fallback) 설계의 중요성을 배웠습니다.
- **외부 서비스는 변한다**: 사용하던 AI 모델이 종료되어 404 오류가 발생했습니다. 이를 계기로 외부 의존성이 실패해도 핵심 기능(알림)은 유지되도록 설계해야 함을 체감했습니다.
- **의료 도메인의 신뢰성**: AI가 근거 없이 답하지 않도록 데이터 기반으로 제한하고, 사용자 확인 단계를 두는 설계가 중요했습니다.
- **버전 관리와 협업**: 브랜치와 Pull Request 기반의 병합 과정을 실제로 운영해 보았습니다.

### 향후 개선 사항
- 등록된 약들 사이의 병용금기 확인: `data/dur_combination_clean.csv`(약 2.3만 건)를 알림 흐름에 연결 (현재는 약 단위 병용금기 목록 조회)
- 사용하지 않는 중복 파일 정리 및 AI 모델 설정 외부화
- 알림 문구 중복 정리, 사진 인식 정확도 검증, 복용 기록 관리, 알림 채널 확장

---

## 5. 프로젝트 구조
```
.github/workflows/notify.yml   자동 실행 설정 (스케줄 + 수동 실행)
src/main.py                    통합 진입점 (알림 처리 / GUI 실행)
src/ai_analyzer.py             AI 안내문 생성
src/drug_db.py                 약 데이터 검색
src/schedule_store.py          복용 일정 읽기·저장
src/photo_identify.py          사진에서 약 이름 판독
src/settings_store.py          로컬 설정 저장
notification/                  Discord 알림 모듈
gui/                           데스크톱 GUI
data/                          약 데이터, 병용금기 데이터, 복용 일정
yaksok/src/                    DUR 연동 프롬프트
```

## 6. 유의 사항
- API 키와 웹훅 주소는 Repository Secrets·`.env`로만 관리하며 저장소에 포함하지 않습니다.
- GitHub Actions의 cron은 지연될 수 있어 30분 창으로 보완했습니다.
- ⚠️ 본 서비스의 안내는 의학적 조언이 아닙니다. 정확한 복용 방법은 약사·의사와 상담하세요.

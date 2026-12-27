# AI Skills Before 2027 — 비주얼 에셋 리서치 및 영상 제작 핸드오프 키트

> 🌐 **언어 / Languages**: [简体中文](../../README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | **한국어**

이 공개 저장소는 영어 YouTube 해설 영상 **"4 AI Skills to Learn Before 2027 (So You Don't Fall Behind)"** 제작을 위해 **Grok Bot**(저작권 검증 비주얼 에셋 리서치)과 **Claude Code**(16:9 영상 빌드 및 편집) 간의 작업 인계를 체계화한 핸드오프 패키지입니다.

---

## 프로젝트 개요

본 영상은 웹사이트 출시 일정이 기존 **금요일(Friday)** 초안에서 **"테스트가 완료된 경우에만 화요일(Tuesday, only if testing is done)"** 이라는 최신 Slack 메시지로 변경되며 충돌하는 현실적인 업무 시나리오를 중심으로, 2027년 이전에 익혀야 할 4가지 핵심 AI 스킬을 명확한 우선순위에 따라 다룹니다.

1. **프롬프팅 (Prompting)** — 질문하기 전에 유용하고 검증 가능한 답변의 기준(원문 인용, 작성자, 날짜, 의견 불일치 표시, AI의 임의 결정 금지)을 먼저 정의합니다.
2. **리서치 (Research)** — AI 답변 끝의 링크를 직접 열어 실제 요금제 페이지의 연간 선결제 조건이나 핵심 기능 포함 여부를 원문으로 대조합니다.
3. **자동화 (Automation)** — 매주 반복되는 복사·붙여넣기 작업(예: 폼 제출 → 트리거 → 스프레드시트 기록)을 연결하고, AI 요약 단계를 넣기 전에 빈 항목 제출이나 중복 제출 테스트를 먼저 수행합니다.
4. **에이전트 (Agents)** *(앞의 세 가지 스킬이 안정화된 뒤 마지막에 도입)* — 링크 없이 모호한 지시를 처리하기 위해 파일을 탐색할 때 작업 범위를 좁게 제한하고, 열지 못한 파일이 없는지 사람이 직접 검토합니다.

---

## 저장소 구조

```text
.
├── README.md                              # 프로젝트 개요 및 핸드오프 가이드
├── SCRIPT_LOCKED.md                       # 확정된 영어 내레이션 스크립트 (발화 기준 약 827단어)
├── GROK_BOT_ASSET_PROMPT.md               # Grok Bot용 비주얼 에셋 리서치 및 권리 검증 프롬프트
├── CLAUDE_CODE_START_HERE.md              # Claude Code용 영상 제작 실행 프롬프트 (복사용)
├── CLAUDE_CODE_HANDOFF.md                 # 빌드 순서, UI 컴포넌트 명세, 러닝타임 추정 및 QA 기준
├── SOURCES_AND_RIGHTS.md                  # 라이선스 증빙, SHA-256 해시 및 미업로드 에셋 기록
├── asset_manifest.csv                     # 후보 에셋 메타데이터 및 공개 재배포 허용 여부 매니페스트
├── shot_asset_map.csv                     # 전체 22개 비트(01–22) 내레이션 앵커 및 시각 연출 맵
└── assets/                                # 공개 GitHub 재배포가 검증된 SVG 아이콘만 포함
    ├── icon_calendar_tango_pd.svg         # A01: 캘린더 아이콘 (퍼블릭 도메인)
    ├── icon_magnifier_tango_pd.svg        # A02: 돋보기 / 검색 아이콘 (퍼블릭 도메인)
    ├── icon_spreadsheet_tango_pd.svg      # A03: 스프레드시트 아이콘 (퍼블릭 도메인)
    ├── icon_document_tango_pd.svg         # A04: 문서 아이콘 (퍼블릭 도메인)
    ├── icon_warning_tango_pd.svg          # A05: 경고 아이콘 (퍼블릭 도메인)
    ├── icon_message_new_tango_pd.svg      # A06: 새 메시지 아이콘 (퍼블릭 도메인)
    ├── icon_robot_wmf_cc0.svg             # A07: 로봇 아이콘 (CC0 1.0)
    ├── icon_checkmark_circle_pd.svg       # A08: 체크마크 원형 아이콘 (퍼블릭 도메인 / CC0)
    └── icon_robot_openmoji_ccbysa4.svg    # A09: OpenMoji 로봇 아이콘 (CC BY-SA 4.0, 출처 표기 필수)
```

### 주요 파일 안내

- [`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md) — 확정된 영어 내레이션 원고입니다. 제작자의 명시적 승인 없이는 발화 문구나 순서를 변경하지 마세요.
- [`GROK_BOT_ASSET_PROMPT.md`](../../GROK_BOT_ASSET_PROMPT.md) — 확정 스크립트와 함께 Grok Bot에 입력하는 프롬프트로, 크리에이티브 목표, 엄격한 라이선스 검증 규칙, 22개 비트의 비주얼 계획을 정의합니다.
- [`asset_manifest.csv`](../../asset_manifest.csv) 및 [`shot_asset_map.csv`](../../shot_asset_map.csv) — 후보 에셋(`A01`~`A15`)과 자체 제작 그래픽(`GFX-01`~`GFX-22`)을 비트 `01`~`22`의 내레이션 시작 문구와 정확히 매핑한 매니페스트입니다.
- [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) — Wikimedia Commons 라이선스 검증 내역, SHA-256 체크섬, 크레딧 표기 요건, 그리고 공개 저장소에 업로드하지 않은 항목(`VIDEO_USE_ONLY`, `LINK_ONLY`, `RIGHTS_UNCLEAR`, `REJECTED`)의 사유를 기록합니다.
- [`CLAUDE_CODE_HANDOFF.md`](../../CLAUDE_CODE_HANDOFF.md) — 1080p 디자인 시스템, 재사용 가능한 모의 UI 컴포넌트, 정직한 러닝타임 추정치, QA 체크리스트를 담은 핸드오프 문서입니다.
- [`CLAUDE_CODE_START_HERE.md`](../../CLAUDE_CODE_START_HERE.md) — 에셋 패키지가 준비된 후 Claude Code에 바로 붙여넣어 영상 제작을 시작할 수 있는 지시 프롬프트입니다.

---

## 정직한 러닝타임 추정

[`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md)는 제목을 포함해 840단어이며, 실제 발화 분량은 **약 827단어**입니다.

- 분당 **130~150단어(wpm)** 의 자연스러운 말하기 속도를 기준으로 음성만 측정하면 **약 5.5~6.4분**입니다.
- 비트 전환 시의 자연스러운 호흡과 간격을 포함해도 **약 6.0~6.8분**으로, 희망 목표치인 7~9분보다 짧습니다.
- **편집 원칙**: 전체 편집을 구축하기 전에 실제 보이스 트랙 길이를 먼저 측정해 보고해야 합니다. **목표 시간을 맞추기 위해 장면을 인위적으로 늘리거나(패딩) 승인 없이 내레이션을 수정하는 행위는 금지**됩니다.

---

## 제작 워크플로 (Grok Bot → Claude Code)

### 1. 에셋 리서치 및 권리 필터링 (Grok Bot)

1. [`GROK_BOT_ASSET_PROMPT.md`](../../GROK_BOT_ASSET_PROMPT.md) 내용을 Grok Bot에 복사하고 [`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md)를 첨부합니다.
2. 모든 후보 에셋의 권리 상태를 `REDISTRIBUTABLE`, `VIDEO_USE_ONLY`, `LINK_ONLY`, `RIGHTS_UNCLEAR`, `REJECTED`로 엄격히 구분합니다.
3. 공개 GitHub 저장소에서의 원본 재배포가 확인된 `REDISTRIBUTABLE` 파일만 [`assets/`](../../assets/) 폴더에 커밋합니다. Pexels 영상 등 `VIDEO_USE_ONLY` 자료가 필요한 경우 로컬에서만 다운로드하고 클립 URL과 라이선스 조건을 [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md)에 기록합니다.

### 2. 영상 빌드 및 품질 검수 (Claude Code)

리서치 산출물이 모두 준비되면 [`CLAUDE_CODE_START_HERE.md`](../../CLAUDE_CODE_START_HERE.md)의 프롬프트를 Claude Code에 입력하고 [`CLAUDE_CODE_HANDOFF.md`](../../CLAUDE_CODE_HANDOFF.md)의 빌드 순서를 따릅니다.

1. **16:9 디자인 시스템 (`1920×1080`)**: 모바일 화면에서도 선명히 읽히는 큰 타이포그래피(본문 `48 px` 이상, 핵심 키워드 `72 px` 이상), 뉴트럴 컬러 팔레트와 조건/경고용 강조색 1종, 그리고 화면 모서리에 고정된 **`ILLUSTRATIVE EXAMPLE`** 배지를 적용합니다.
2. **재사용 가능한 자체 제작 UI 컴포넌트 (`GFX-01`~`GFX-22`)**:
   - 모의 채팅 메시지 카드(가상의 이름 사용, Slack 로고 미사용) 및 모의 공유 문서
   - AI 답변 카드 및 구조화된 프롬프트 카드
   - 4단계 경로 바(`Prompting → Research → Automation → Agents`, Agents는 `"later"`로 회색 비활성 처리)
   - 워크플로 노드 다이어그램(`Form → Trigger → Sheet`) 및 스프레드시트 그리드
   - `"couldn't open"`(열 수 없음) 상태를 포함한 파일 목록, `DRAFT` 스탬프, `✓` / `⚠` 체크리스트
3. **금요일 / 화요일 반복 모티프**: 캘린더 아이콘(`A01`)이 포함된 두 날짜 칩과 `"only if testing is done"` 조건 태그를 비트 `01`, `04`, `06`, `15`, `16`에 일관되게 배치합니다.
4. **22개 비트 조립 및 최종 출력**: [`shot_asset_map.csv`](../../shot_asset_map.csv) 순서에 맞춰 비트 `01`~`22`를 내레이션 앵커에 정렬합니다. 짧은 타이밍·스타일 샘플을 먼저 렌더링해 실측 음성 길이를 보고한 뒤, 1080p MP4 영상, 자막, 편집 가능한 프로젝트 원본, 최종 에셋·출처 매니페스트, QA 리포트를 생성합니다.

---

## 검증된 에셋 및 저작권 준수

### `assets/` 내 재배포 가능 아이콘 목록

[`assets/`](../../assets/)에 포함된 9개의 SVG 파일은 모두 영상 제작 활용 및 공개 GitHub 재배포 권한이 검증되었습니다(SHA-256 해시 및 원본 URL은 [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) 참조).

| ID | 파일 경로 | 제작자 / 프로젝트 | 라이선스 | 출처 표기 요건 |
|---|---|---|---|---|
| `A01` | [`assets/icon_calendar_tango_pd.svg`](../../assets/icon_calendar_tango_pd.svg) | Tango Desktop Project (HarJIT 편집) | 퍼블릭 도메인 | 표기 불필요 |
| `A02` | [`assets/icon_magnifier_tango_pd.svg`](../../assets/icon_magnifier_tango_pd.svg) | Tango Desktop Project | 퍼블릭 도메인 | 표기 불필요 |
| `A03` | [`assets/icon_spreadsheet_tango_pd.svg`](../../assets/icon_spreadsheet_tango_pd.svg) | Tango Desktop Project | 퍼블릭 도메인 | 표기 불필요 |
| `A04` | [`assets/icon_document_tango_pd.svg`](../../assets/icon_document_tango_pd.svg) | Tango Desktop Project | 퍼블릭 도메인 | 표기 불필요 |
| `A05` | [`assets/icon_warning_tango_pd.svg`](../../assets/icon_warning_tango_pd.svg) | Tango Desktop Project | 퍼블릭 도메인 | 표기 불필요 |
| `A06` | [`assets/icon_message_new_tango_pd.svg`](../../assets/icon_message_new_tango_pd.svg) | Tango Desktop Project | 퍼블릭 도메인 | 표기 불필요 |
| `A07` | [`assets/icon_robot_wmf_cc0.svg`](../../assets/icon_robot_wmf_cc0.svg) | Bilboq (Wikimedia Commons) | CC0 1.0 | 표기 불필요 |
| `A08` | [`assets/icon_checkmark_circle_pd.svg`](../../assets/icon_checkmark_circle_pd.svg) | andrea_S (Openclipart) | 퍼블릭 도메인 / CC0 | 표기 불필요 |
| `A09` | [`assets/icon_robot_openmoji_ccbysa4.svg`](../../assets/icon_robot_openmoji_ccbysa4.svg) | OpenMoji | CC BY-SA 4.0 | **사용 시 표기 필수** (수정 시 동일 라이선스 유지) |

> **`A09` 크레딧 표기 안내**: 최종 영상에서 `A09` 아이콘을 실제로 사용한 경우에만 화면 또는 영상 설명란에 아래 문구를 표기해야 합니다.
> `Robot Face by OpenMoji – CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/)`

### 예시 화면의 투명성 및 상표권 보호 원칙

- **가상의 설명용 예시 명시**: 스크립트에 등장하는 Slack 스레드, Google 문서, AI 답변, 매니저 보고, 요금 비교(가상의 `"Vendor A"` 사용), 워크플로 테스트, 스프레드시트 행, 에이전트 파일 탐색은 모두 이해를 돕기 위한 가상 예시입니다. 실제 제품 벤치마크나 실측 결과처럼 연출해서는 안 됩니다.
- **플랫폼 명칭 텍스트 표기**: `Make`, `Zapier`, `n8n`은 일반 텍스트로만 표기하며, 상표권 검토가 완료되지 않은 공식 로고 사용이나 보증 암시를 피합니다.
- **미검증 에셋 업로드 금지**: `A10`~`A15`(`RIGHTS_UNCLEAR`, `LINK_ONLY`, `REJECTED`, `VIDEO_USE_ONLY`)는 [`assets/`](../../assets/)에 업로드하지 않고 [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md)에 검토 내역만 보존합니다.

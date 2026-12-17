<p align="center"><a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-libcowork-dark.svg"><img src="assets/card-libcowork-light.svg" width="640" alt="두 서가의 점수 차이가 기준보다 작아, 두 후보와 근거를 사서에게 넘긴다"></picture></a></p>

<h1 align="center">로욜라도서관 분류기호 부여 업무 자동화</h1>

<p align="center"><b>LibCowork</b> · 사서-AI 협업 청구기호 부여 시스템 데모<br>
<em>확실한 책은 답 하나로, 판단이 갈리는 책은 두 후보와 근거를 사서에게</em></p>

<p align="center">
  <a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><img src="assets/btn-demo.svg" height="30" alt="데모 열기"></a>&nbsp;
  <a href="https://github.com/HAICoLab/sogang_renAIssance"><img src="assets/btn-official.svg" height="30" alt="공식 저장소"></a>&nbsp;
  <a href="https://github.com/lilmosy/lib-cowork"><img src="assets/btn-agent.svg" height="30" alt="에이전트 코드"></a>
</p>

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.05 – 2026.09 |
| 구분 | 2026 서강대학교 생성형 AI 아이디어 공모전 **우수상** (250개 이상 팀 중 3위) |
| 팀 | Sogang renAIssance (5인), 지도교수 허윤석 |
| 역할 | 조소영 — PoC 설계·구현 리드 |
| 성과 | 권당 처리 시간 약 20분 → 3분 (작업자 2인이 데모로 직접 측정) |
| 공식 저장소 | [HAICoLab/sogang_renAIssance](https://github.com/HAICoLab/sogang_renAIssance) |

---

## 개요

사서는 새 책 한 권마다 같은 조회를 반복합니다. 업체가 붙인 082 번호를 본교 서가에서 확인하고, 종합목록에서 타 대학의 분류를 세고,
다시 본교 서가와 대조한 뒤 책 소개를 찾아 읽습니다. 판단 기준은 사서 개인의 경험에 있어 사람마다 결과가 갈립니다.

LibCowork는 이 조회와 비교를 시스템이 대신하고, **판단이 갈리는 책만 근거와 함께 사서에게 넘깁니다.**
최종 청구기호는 언제나 사서가 확정합니다.

## 처리 흐름

```text
신착 도서 서지정보
        ↓
후보 서가 수집      업체 082 번호 · 종합목록 타 대학 분류 · 본교 장서 키워드
        ↓
적합도 채점         후보 서가마다 실제 소장 도서와 비교 (주제·관점, 자료 성격·용도)
        ↓
판정               1순위가 기준을 넘고 2순위와 충분히 차이 나면 추천
        ↓          그렇지 않으면 두 후보와 근거를 사서에게 전달
사서 확정
```

## 역할 분담

| 담당 | 하는 일 |
| --- | --- |
| **시스템** | 서지·종합목록·본교 장서 조회, 후보 서가 수집 |
| **AI** | 후보 서가별 적합도 채점과 근거 작성 |
| **사서** | 후보와 근거를 보고 청구기호 확정, 기각 사례 기록 |

## 화면 구성

| 화면 | 내용 |
| --- | --- |
| 종합목록 (시작 화면) | KERIS 종합목록. 책을 고르면 대학별 소장·분류기호를 보여 줍니다. |
| 서지 | 본교 장서를 서명·저자·청구기호·키워드·ISBN·제어번호로 검색합니다. |
| 편목 | 청구기호가 없는 신착 도서 대기열. AI-search로 후보·점수·근거를 받고, 후보를 852에 넣어 저장합니다. |
| 기각사례 | AI 추천이 사서의 최종 판단과 달랐던 사례를 모읍니다. |

화면 왼쪽 아래 사용법 패널에 둘러보는 순서가 있습니다.

## 정적 배포판 안내

공모전 원본은 로컬 Python 서버가 1.3GB 장서 DB를 조회하고 LLM을 실시간으로 호출합니다.
이 저장소는 서버 없이 GitHub Pages에서 동작하도록 **데이터 공급 방식만 바꾼 배포판**이며, 화면과 동작 로직은 원본과 같습니다.

| 원본 | 이 저장소 |
| --- | --- |
| 서버가 장서 DB 조회 | 장서 DB 부분집합(14만 건)을 브라우저 안 SQLite([sql.js](https://sql.js.org))로 열어 같은 SQL 실행 |
| LLM 실시간 호출 | 파이프라인을 한 번 실행해 저장한 결과 JSON (편목 대기열 5건) |

방문자가 어떤 버튼을 눌러도 외부 API는 호출되지 않습니다.

## 저장소 구성

| 경로 | 내용 |
| --- | --- |
| `library_system.html` | 데모 화면 |
| `data/books.db.gz` | 본교 장서 DB 부분집합 |
| `data/catalog_sample.json` | 종합목록 레코드와 대학별 소장 기록 |
| `data/classify/*.json` | 편목 대기열 5건의 AI 결과 |
| `vendor/sql-wasm.*` | sql.js 1.12.0 |

## 로컬 실행

```bash
python3 -m http.server 8000
# http://localhost:8000/library_system.html
```

`file://`로 직접 열면 데이터 파일을 읽지 못합니다.

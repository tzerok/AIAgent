# AI 강사 Agent v2.0

> PDF 강의 자료를 넣으면 **페이지별 강의 대본 → 음성(TTS) → 강의 영상 → 자막(VTT) → 확인 퀴즈**까지 자동으로 만들어 주는 LangGraph 기반 AI 강사 에이전트

KT AIVLE 미니프로젝트3 · 3일차 조별과제 (Step2, 미션③ 필수 + 미션④ 선택)

---

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 다중 페이지 처리 | PDF 전체를 파싱한 뒤 페이지마다 같은 파이프라인을 반복하고, 마지막에 영상 하나로 합칩니다 |
| Vision 캡셔닝 | 페이지 스냅샷을 Vision LLM으로 분석해 표·차트·다이어그램처럼 텍스트로 잡히지 않는 정보를 보완합니다 |
| 웹 검색 보강 | Tavily 검색을 신뢰 도메인 14곳으로 제한하고, "검색 점수 50% + 원문 단어 겹침 50%"로 재정렬해 상위 3개만 사용합니다 |
| HITL | 검색 결과를 사람이 확인하고 승인 / 제외 / 직접 보완할 수 있습니다 |
| Writer / Reviewer | 대본 작성 후 별도 LLM이 검토해 `APPROVED` / `REJECTED`를 판정하고, 반려되면 피드백을 반영해 다시 씁니다 |
| 페이지 간 흐름 | 첫 페이지만 인사, 마지막 페이지만 감사 인사, 중간 페이지는 연결어로 이어지게 합니다 |
| 퀴즈 생성 + 검증 | 페이지마다 4지선다 1문항을 만들고, 검증 노드가 직접 풀어 보며 정답·해설을 확인한 문제만 남깁니다 |
| TTS + 영상 | `gpt-4o-mini-tts`로 말투를 지시해 음성을 만들고, FFmpeg로 페이지 이미지와 합쳐 1920×1080 mp4를 만듭니다 |
| 자막(VTT) | 추가 API 호출 없이 문장 분할 + 글자 종류별 읽기 가중치로 타이밍을 추정합니다 |
| Gradio 웹 앱 | 강의 제작 · 영상 시청(자막) · 퀴즈 풀이 3개 탭, 비밀번호 보호 공개 링크 |

## 그래프 구조

```
START → parse_all → caption_image → tool_search → hitl → gen_page → write_script → review_script
                         ▲                                              ▲               │
                         │                                              └── REJECTED ───┤
                         │                                                              │ APPROVED
                         │                                                              ▼
                         │                     tts ← quiz_verify ← quiz_gen ←───────────┘
                         │                      │
                         │                      ▼                         ABORT (반려 한도 초과) → END
                         │                 make_video → acc_step
                         └──── CONTINUE ─────────────────┘ │
                                                           │ DONE
                                                           ▼
                                                        concat → END
```

| 노드 | 역할 | 주요 출력 State |
| --- | --- | --- |
| `parse_all` | PyMuPDF 텍스트 + pdf2image 스냅샷 + 제목 추출 (1회) | `pages`, `n_pages`, `page_index` |
| `caption_image` | 현재 페이지 이미지 Vision 캡션 | `cur_page_text`, `cur_page_image`, `cur_image_caption` |
| `tool_search` | 신뢰 도메인 웹 검색 + 관련도 재정렬 | `cur_search_query`, `cur_search_results`, `cur_search_context` |
| `hitl` | 검색 결과 사람 확인 (Enter / s / 보완 입력) | `cur_hitl_status`, `cur_hitl_response` |
| `gen_page` | 원문 > 이미지 > 검색 우선순위로 내용 정리 | `cur_page_content` |
| `write_script` | 페르소나 + 페이지 위치 규칙으로 60~90초 대본 작성 | `cur_script_draft` |
| `review_script` | 대본 검토, 반려 횟수 집계 | `cur_review_decision`, `cur_review_feedback`, `cur_script`, `abort_reason` |
| `quiz_gen` | 4지선다 퀴즈 1문항 생성 + 형식 검사 | `cur_quiz_draft` |
| `quiz_verify` | 퀴즈 정답·해설 재검증 | `cur_quiz_verified`, `cur_quiz_verify_decision` |
| `tts` | 대본 → mp3 | `cur_audio`, `cur_audio_duration` |
| `make_video` | 이미지 + mp3 → mp4 | `cur_video` |
| `acc_step` | 결과 누적, `page_index` +1, `cur_*` 초기화 | `scripts`, `audios`, `videos`, `quizzes`, `step_decision` |
| `concat` | 영상 병합 + VTT 자막 생성 | `final_video`, `final_vtt` |

### State 설계 원칙

- 입력/설정(`pdf_path`, `work_dir`, `prompt`)은 실행 내내 바뀌지 않습니다.
- 현재 페이지 임시값은 `cur_*`, 페이지별 누적 결과는 리스트로 분리합니다.
- 누적 리스트는 `acc_step`만 쓰고, 이 노드가 다음 페이지로 넘어가기 전에 모든 `cur_*`를 초기화합니다.
- 각 노드는 자기가 쓰는 키만 반환합니다 (조원 간 통합 충돌 방지).

## 기술 스택

- **Orchestration**: LangGraph (`StateGraph`, `MessagesState`)
- **LLM / Vision**: OpenAI `gpt-4.1-mini` (temperature 0.2) via `langchain-openai`
- **TTS**: OpenAI `gpt-4o-mini-tts`
- **Search**: Tavily (`tavily-python`, `langchain-tavily`)
- **Document / Media**: PyMuPDF, pdf2image (poppler), Pillow, FFmpeg
- **UI**: Gradio 5/6 호환
- **Runtime**: Google Colab

## 실행 방법

### 1. 환경 준비 (Colab)

```bash
sudo apt-get install -y poppler-utils ffmpeg
pip install langchain-openai langchain-community pymupdf pdf2image pillow gradio langchain-tavily tavily-python
```

### 2. API 키 설정

Colab 왼쪽 메뉴 **보안 비밀(🔑)** 에 다음 키를 등록합니다.

| 이름 | 용도 |
| --- | --- |
| `OPENAI_API_KEY` | LLM, Vision, TTS |
| `TAVILY_API_KEY` | 웹 검색 |
| `LANGSMITH_API_KEY` | (선택) 트레이싱 |

```python
from google.colab import userdata
os.environ['OPENAI_API_KEY'] = userdata.get('OPENAI_API_KEY')
os.environ['TAVILY_API_KEY'] = userdata.get('TAVILY_API_KEY')
```

### 3. 노트북 실행 순서

1. **1. 환경준비** 셀 전체 실행 (드라이브 마운트, 라이브러리, 키, 유틸 함수)
2. **2. 미션③** 의 State · 노드 · `build_graph()` 셀 실행 → `app` 컴파일
3. 직접 실행:
   ```python
   state = {"messages": [], "pdf_path": pdf_path, "work_dir": "./output",
            "prompt": {"voice": "alloy", "tone": tts_style}}
   final_state = app.invoke(state, config={"recursion_limit": 100})
   ```
   - 페이지마다 HITL 입력창이 뜹니다: `Enter` 그대로 진행 · `s` 검색 결과 제외 · 텍스트 입력 시 강의 내용에 반영
4. 또는 **3. Web APP(Gradio)** 셀 실행 → 접속 비밀번호 입력 → 출력된 `*.gradio.live` 링크에서 아이디 `admin`으로 접속

### 4. 산출물

```
output/
├── media/page_01.png ...      # 페이지 스냅샷
├── narration_01.mp3 ...       # 페이지별 음성
├── video_01.mp4 ...           # 페이지별 영상
├── final_lecture.mp4          # 최종 강의 영상
└── final_lecture.vtt          # 최종 자막
```

## 실행 결과 (sample2.pdf · 3페이지 · 주제: 모델 모니터링)

| 페이지 | 제목 | 대본 특징 |
| --- | --- | --- |
| 1 | 모델 모니터링 | 인사로 시작, Vision 캡션으로 대시보드 예시(예측 vs 실제 그래프) 언급 |
| 2 | 컨셉 드리프트 | "이어서"로 연결, 코로나19 사례 설명 |
| 3 | 두 가지 접근 방식 | 배치 vs 실시간 모니터링 비교 후 감사 인사로 마무리 |

- 1페이지 단독 테스트: 초안 360자, 한 번에 APPROVED, 음성 약 57.5초
- 최종 영상 `final_lecture.mp4` + 자막 `final_lecture.vtt` 생성

# ThinkFlow (가칭) 기획서 (polished by GPT)
나만을 위한 궁극의 브레인스토밍 투두 리스트 앱

---

## 1. 서비스 목적  
사용자가 떠오르는 아이디어를 **하나의 흐름으로 자연스럽게 연결**하여 정리할 수 있는 개인용 생산성 도구를 만든다.  
‘아이디어 → 메모 → 태그로 구조화 → 할 일(Task)로 전환 → 포스팅(Post)으로 기록’까지 이어지는 과정을 통합된 환경에서 제공한다.

---

## 2. 서비스 타겟  
- 구글 Docs, 스프레드시트, 노션 등으로 아이디어가 분산되는 게 불편한 사람 
- 짧은 메모와 긴 포스팅을 한 시스템 안에서 관리하고 싶은 사람  
- 공부/연구/작업 아이디어가 많아 정리 흐름이 자주 끊기는 사람  
- “생각 → 실행 → 기록” 흐름을 하나의 서비스 안에서 관리하고 싶은 사람

---

## 3. 핵심 가치  
1. **생각의 흐름을 끊지 않는 정리 방식**  
   - 짧은 메모 → 태그 → 태스크 → 포스팅으로 자연스러운 확장  
2. **일관된 데이터 모델**  
   - Task, Memo, Post를 Item으로 통합하여 확장성과 CRUD 구조 단순화  
3. **태깅 기반의 유연한 필터링**  
   - 사용자 지정 태그 + 색상 + 검색  
4. **LLM 기반 아이디어 확장**  
   - 여러 메모 묶음을 분석해 요약/확장/포스팅 초안 생성  

---

## 4. Painpoint  
- 메모/태스크/아이디어가 여러 서비스에 **분산되어 흐름이 끊김**  
- 짧은 메모와 긴 기록이 **서로 다른 도구에 저장됨**  
- 태스크는 기한 중심, 메모는 태그 중심이라 **정리의 기준이 분리됨**  
- 메모가 많아질수록 **우선순위와 방향성을 잡기 어려움**

## 5. Wowpoint  
- 메모 → 태그 → 태스크 → 포스팅이 **하나의 데이터 모델로 자연스럽게 연결**  
- 태스크 ↔ 포스팅 **상호 변환 가능**  
- LLM으로 “내가 요즘 무슨 생각을 하고 있는지” 자동 분석  
- 간트 차트 + 캘린더 + 할 일 + 태그 필터가 한 곳에 모인 **고밀도 Productivity UI**

---

## 6. 기능 나열  

### ✔ 공통 요소  
- 태그 CRUD  
- 전역 검색 (title/content 기반)  
- 댓글 CRUD (모든 아이템에 대해, 디스커션 기능 지원) 
- Item 단위의 CRUD  
- 태그 기반 필터링  

| Task | Memo | Post |
|-------|-------|-------|
| 리액트 과제 끝내기 ~11. 23. | 백준 알고리즘 테스팅 써볼까? <br> 태그: 코딩, 공부 | 제목: 멱등성 (태그: 코딩, 백엔드)
| TS 공식 문서 읽어보기 | 길막하지마 길막지마 차이 <br> 태그: 언어학, 형태론 | 내용: like의 경우, 이미 좋아요가 되어 있어도 상관 없으므로 서비스에서 에러 X (항상 200 리턴) <br> unlike의 경우, 좋아요를 안 눌렀어도 상관 없으므로 서비스에서 에러 X (항상 204 리턴) |


### ✔ Task  
- 기한 있는 태스크 / 기한 없는 태스크  
- 완료 체크박스  
- 우선순위(optional)  
- 캘린더 시각화  
- 간트 차트  
- 태그 필터  
- Task → Post 승격  
- Task 완료 후 관련 메모 기반 자동 회고(Post 생성, LLM)

### ✔ Memo  
- 제목 없이도 빠르게 메모 생성  
- 자유 태그 설정  
- 메모 여러 개(+ 댓글)를 묶어서 LLM 질의  
- 메모는 Post 목록 내에서 “단순 메모” 형태로 표시

### ✔ Post  
- 제목 + 본문 (본문은 없어도 가능)  
- 공부 기록, 생각 정리 등을 포스팅 형식으로 저장  
- 태그 필터 + 검색  
- LLM으로 포스팅 초안 생성

---

## 7. 데이터 모델 (DB 설계 초안)

### **Item**  
| field | type | description |
|-------|------|-------------|
| id | PK | 고유 ID |
| type | 'memo' or 'task' or 'post' | 아이템 종류 |
| title | string | 제목 |
| content? | string | 내용(없어도 됨) |
| createdAt | datetime | 생성 시각 |
| updatedAt | datetime | 수정 시각 |

### **TaskDetail**  
| field | type | description |
|-------|------|-------------|
| itemId | FK | Item.id |
| dueDate? | datetime | 기한 |
| isDone | boolean | 완료 여부 |
| repeatUnit? | string | 반복 주기(optional) |
| priority? | number | 우선순위(optional) |

### **Tag**  
| field | type |
|-------|-------|
| id | PK |
| name | string |
| color | string |

### **ItemTag (N:N)**  
| field | type |
|-------|-------|
| itemId | FK |
| tagId | FK |

### **Comment**  
| field | type |
|-------|-------|
| id | PK |
| itemId | FK |
| content | string |
| createdAt | datetime |
| updatedAt | datetime |

---

## 8. 페이지 구조  

### **Task Page**  
- 상단: 간트 차트  
- 좌하단: 캘린더  
- 우하단: 할 일 리스트 + 생성 모달  
- 태그 필터, 검색  
- (optional) Task–Post 변환 버튼  
<img width="934" height="611" alt="image" src="https://github.com/user-attachments/assets/b3d01bfc-d5ae-4f58-a814-c829a919a8f2" />

### **Post/Memo Page**  
- 메모 + 포스트가 섞여 리스트로 표시  
- 태그 필터, 검색  
- 페이지네이션  
- 포스팅 생성 모달  
- (optional) 캘린더/포스트 분할/통합 뷰
<img width="963" height="563" alt="image" src="https://github.com/user-attachments/assets/2adb6120-e333-46b7-9c81-37b0568378c0" />

(참고: 이미지는 Figma AI 생성으로 만들어짐, 일단 레퍼런스용이고 저런 디자인을 따르긴 할 것이나 완벽하게 똑같지는 않을 예정)

---

## 9. LLM 연동 기능 (넣고 싶음)
- 여러 메모 묶음 → “내 관심사/주제 정리해줘”  
- 메모 기반 포스팅 자동 생성  
- Task 완료 후 → 댓글, 메모 기반 “회고 포스팅 초안 생성”  
- 연구 아이디어/공부 방향 자동 확장  

---

## 10. 사용 기술 (예정)  
- **React + TypeScript**  
- **Express + Node.js**  
- **DB:** SQLite 또는 PostgreSQL  
- **상태관리:** React Query 중심, Context 최소  
- **아키텍처:** Feature-based directory, 컴포넌트 단일 책임  
- **배포:** Vercel(프론트) + Render/Railway(백엔드) (할 수 있다면)
- **LLM:** Gemini(연동) + GPT(코드 도움

---
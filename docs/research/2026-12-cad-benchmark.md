# CAD 5종 강좌·기능 조사 (2026-12)

사용자 요청: Onshape·Shapr3D·Fusion·OpenSCAD·(Auto)CAD의 사용법 강좌를 모두 보고, 강좌에 안 나오는 기능도 조사해서
**우리 앱에 넣을 것**과 **더 다듬을 것**을 찾기. 계획표는 다음 요청에서 만든다 — 이 문서는 조사 결과만.

## 0. 조사 방법과 한계

- **영상은 직접 볼 수 없어서**, 강좌마다 **목차·강의 글(수업 노트)·공식 도움말 목록·릴리스 노트**를 읽었다.
  영상의 화면 조작 하나하나는 못 봤고, 대신 강의가 다루는 도구·순서·예제를 글로 확인했다.
- 읽은 양
  | 프로그램 | 읽은 것 |
  |---|---|
  | Fusion | 공식 30일 강좌(2026판·2019판) **30일 목록 전부** + 2026판 1~15일 강의 글(도구 쓰임 세어 봄), 도면 작업 공간 명령 참조, 솔리드 수정 도구 목록, 2026 릴리스 요약 |
  | Onshape | Learning Center의 **강좌 약 200개 제목·학습 경로 13개**(사이트맵), 공식 도움말 **538쪽 목록**(스케치 54종·파트 스튜디오 90여 종·조립·도면·렌더·CAM·데이터 관리), 2026 개선 노트 요약 |
  | Shapr3D | 도움말 **436쪽 제목 전부**(강좌 시리즈·도구 설명·릴리스 노트 5.400~26.230), 리뷰(펜·터치 설계). 본문은 사이트가 자동 읽기를 막아(403) 제목·검색 요약만 |
  | OpenSCAD | 공식 튜토리얼 **9장·45절 목차 전부**, 치트시트(언어 전체), 사용자 설명서 첫 장, Customizer 설명, 2025 Manifold 엔진 소식 |
  | AutoCAD | Autodesk 「Hitchhiker's Guide to AutoCAD Basics」 **12주제와 주제별 명령 42개**, 일반 입문 강좌들의 목차(검색 요약), AutoCAD 2026 새 기능 |
- “CAD”는 AutoCAD로 보았다(2D 제도의 표준 도구).
- 한계: 최신 Onshape 강좌 내용(로그인 필요)과 Shapr3D 도움말 본문은 제목·요약 수준. 기능 이름과 범위는 확인했지만 세부 동작은 다음에 해당 기능을 만들 때 다시 본다.

---

## 1. 프로그램별 강좌 요약

### 1.1 Fusion — 「Learn Fusion in 30 Days」 (Product Design Online, 공식 추천 입문 강좌)

| 일 | 예제 (2026판) | 배우는 도구 |
|---|---|---|
| 1 | 장난감 블록 | 2D 스케치·돌출·쉘·필렛(“90%의 설계에 쓰는 4가지”), 직사각형 패턴, 리브/웹 |
| 2 | 유리 탄산 병 | **캔버스(사진 밑그림)**, 맞춤점 스플라인, 회전, 쉘, 모양(외관) |
| 3 | 클립 | 경로 스케치 + **스윕** |
| 4 | 복잡한 병 | **로프트**, 오프셋 평면, 교차(Intersect), 미러, 나사(thread) |
| 5 | 얼음 틀 | 중심 사각형, 원점 평면 활용, 패턴, 스윕 |
| 6 | 육각 너트 | 다각형, **모따기, 나사(Thread), 대칭 평면(Midplane)**, 구멍, 타임라인 편집 |
| 7 | 자전거 손잡이 | **엠보스(글자 새기기)**, 원통 위 투영, 교차, 텍스트 |
| 8 | 문 받침 | 경로 기반 돌출, 패턴, 필렛 |
| 9 | LED 전구 | **기본 도형(구·원통)**, **코일**, 나사, 외관 |
| 10 | 휴대폰 케이스 | SVG 무늬 삽입·돌출 |
| 11 | 개 밥그릇 | 회전, 트림, **컴포넌트**, **단면 분석(Section Analysis)** |
| 12 | 오거 비트 | 맞춤 나선(Helix 애드인), 컴포넌트 |
| 13 | 컴포넌트와 조립 | **바디 vs 컴포넌트**, 정의 완료 스케치 |
| 14 | 일자 드라이버 | 구속 위주 스케치, 로프트 |
| 15 | 화가 삼각대 | 로프트, 원형 패턴, 컴포넌트 |
| 16 | 스케치 완전 정의 | 이유·방법 |
| 17 | 구속 12가지 | 구속 전체 설명 + 도전 과제 |
| 18 | **STL 메쉬 → 솔리드** | 메쉬 변환, 메쉬 작업 공간 |
| 19 | 매개 변수 상자 | **사용자 매개 변수(User Parameters)** |
| 20 | 3D 프린팅 경첩 | 공차·인쇄 간격 |
| 21~22 | 1·2파트 몰드 | **결합(Combine: 빼기)**, 바디 나누기, 파팅 라인 |
| 23 | 조인트 입문 | **조인트**(움직임 정의) |
| 24 | 판금 입문 | 플랜지·전개도 |
| 25 | 곡면 모델링 입문 | 패치(곡면) 작업 공간, 두께 주기 |
| 26 | 메쉬 도구 입문 | 메쉬 정리·줄이기 |
| 27 | T-스플라인 입문 | **Form(조각) 모델링** |
| 28 | 렌더링 입문 | 외관·환경·렌더 |
| 29 | 2D 도면 작업 공간 | 기본·투영·단면·상세 뷰, 치수, 부품표 |
| 30 | 애니메이션 입문 | 분해 애니메이션 |

2019판은 22~24일이 **조각(T-스플라인) 3강**(이어폰·마우스·호박), 27일 패치, 28~29일 렌더 2강, 30일 애니메이션.

### 1.2 Onshape — Learning Center (강좌 약 200개, 학습 경로 13개)

- **CAD Basics 경로(필수)**: 파라메트릭 피처 기반 CAD 입문 → 스케치 입문 → 파트 스튜디오 입문 → 조립품 입문(메이트) → 도면 입문. 선택: 체험(Test Drive), **검사·수리 도구(끊어진 참조 고치기)**.
- **Onshape Fundamentals(CAD)**: 스케치, 구속·고급 구속·구속 문제 해결, 스플라인 정의, 스케치 패턴·변환·교차, 돌출·회전·로프트·스윕·필렛·모따기, 불리언, 분할, 변환, **변수와 식, 구성(Configurations)**, 외부 참조, 가져오기·내보내기, 측정·질량 특성, 상세 도면.
- **Fundamentals(데이터 관리)**: 문서 관리, **문서 이력과 버전, 가지치기(branch)와 합치기(merge), 합치기 충돌 해결, 비교(Compare)**, 탭 관리·폴더.
- **조립품**: 메이트 커넥터(암시적·명시적), 메이트 종류, **관계(기어·랙앤피니언·나사·직선)**, 조립 패턴·대칭, **이름 붙인 위치(Named positions)**, 간섭 검사, 분해도, 표시 상태, 인스턴스 바꾸기, 복제(Replicate), 스냅 모드, 조립 구성.
- **도면**: 시작하기, 뷰 넣기, 단면·상세·**정렬 단면, 부분(브로큰아웃) 단면, 자르기(크롭), 보조·끊긴(브레이크) 뷰**, 치수·**좌표 치수**, 중심선·중심 표시·가상 교점, **구멍 지시, 부품표·풍선**, 기하 공차(GD&T), 용접·표면 기호, **개정 표**, 맞춤 표, 해칭 설정, 서식 복사(Format painter), 노트, 시트, 표시 상태, **MBD(모델 기반 정의) 도면**.
- **고급 부품·곡면**: 고급 부품 설계, 직접 편집(Direct editing), 곡면 입문·자주 쓰는 곡면 흐름, 브리지 곡선·투영 곡선·곡선 나누기·원뿔 곡선(conic), 복잡한 로프트·스윕, 가변·비대칭·부분·일정 폭 필렛, 필렛 넘침·단면 옵션, 파팅 라인 구배, 나선, 복합 부품, 마스터 모델, **하향식 설계(관리된 맥락 설계)**.
- **그 밖**: 프레임(용접 구조) 기초, 동시 판금, **FeatureScript 기초(사용자 피처 만들기)**, 시뮬레이션 입문, Render Studio, CAM Studio, PCB Studio, API 입문, 출시(Release) 관리, iOS 모바일, 로봇·드론 등 프로젝트 강좌.

### 1.3 Shapr3D — 도움말 강좌 시리즈

- **Shapr3D Basics(Matt Lombard)**: 개요 → 하드웨어·입력 장치 고르기 → 격자·스케치 설정 → 화면 조작 → 2D 스케치 도구 → 복잡한 모양 → 기본 3D → **설계 이력으로 고치기 → 이력 정리**. (Udemy 확장판: 오토바이 덮개·바퀴·핸들·연료 탱크·프레임·엔진 조립·2D 도면)
- **스케치 8부작**: 스케치 만들기, 구속(수평·수직·평행·직교·동심·접선·같음·중점·대칭·일치·고정), 치수 고치기, 스케치 상태(완전 정의 초록·부족 파랑), 스케치 평면 바꾸기, 구성선, 레이아웃 스케치 기법, 스케치 패턴 구속.
- **모델링 기초**: 돌출·회전·로프트·스윕, 불리언, 바디·패턴, 미러·합치기, 필렛(1차·2차), **오프셋 면·면 바꾸기(Replace Face)**, 바디 나누기, 구배.
- **고급 부품·곡면**: 곡선망으로 형상 정의, 곡면 연속성(G0~G2), 복잡한 곡면, 컨셉 설계(빠른 컨셉 1~3부).
- **매개 변수 설계**: 이력 기반 모델링 입문, **구동 스케치(driving sketch)로 클램프·로봇 팔**, 변수와 식·분수, 설정 가능한 선반, 설계 버전.
- **제조**: 제조용 설계 과정, 금형·지그(램프 프로젝트 10여 강), CNC 부품 내보내기, **슬라이서로 바로 보내기(Prusa·Bambu·Orca)**, STL 역설계.
- **표현·협업**: 시각화(재질·데칼·조명), **AR 미리 보기**, Vision Pro 몰입 보기, 2D 도면(뷰·치수), 팀 공간·링크 공유·게시 버전.

### 1.4 OpenSCAD — 공식 튜토리얼 9장

| 장 | 내용 |
|---|---|
| 1 | 화면 구성, cube·translate, cylinder·rotate, 첫 모델(자동차) |
| 2 | 크기 바꾸기(scale), **모델 매개 변수화** |
| 3 | sphere·resize, union·difference·intersection 외 결합 |
| 4 | **모듈**(부품을 함수처럼), 모듈 매개 변수·기본값, 모델을 모듈로 나누기 |
| 5 | 모듈을 다른 파일로(include/use), MCAD 라이브러리 |
| 6 | 변수, 조건 대입, **if로 조건부 생성** |
| 7 | **for 반복으로 패턴**, 패턴의 패턴(중첩 반복) |
| 8 | rotate_extrude, linear_extrude(비틀기·크기) |
| 9 | 수학 계산, **polygon으로 아무 2D 모양**, 수식으로 복잡한 모양 |

치트시트의 나머지: hull·minkowski·offset, text, import(DXF·SVG·STL·3MF), surface(높이맵), projection, 리스트 컴프리헨션, assert·echo, 수식 함수, 특수 변수($fn·$t 애니메이션), **디버그 기호(# 강조, % 투명, ! 이것만, * 끄기)**, **Customizer(주석으로 슬라이더·목록·탭 자동 생성, 프리셋 JSON)**.

### 1.5 AutoCAD — 「Hitchhiker's Guide to AutoCAD Basics」 12주제 + 입문 강좌 공통 구성

| 주제 | 명령 |
|---|---|
| 기초 | UNITS, 명령줄·동적 입력, 단축 명령 |
| 보기 | ZOOM·PAN |
| 형상 | LINE, PLINE, CIRCLE, RECTANG, HATCH, DRAWORDER |
| 정밀 | **OSNAP(객체 스냅)·극좌표 추적·객체 추적**, DIST |
| 레이어 | LAYER(켜기·끄기·동결·잠금, 색·선 종류·굵기) |
| 속성 | PROPERTIES, MATCHPROP, LINETYPE |
| 수정 | MOVE·COPY·ROTATE·MIRROR·OFFSET·**TRIM·EXTEND**·FILLET·STRETCH·ALIGN·PEDIT·EXPLODE·ERASE |
| 블록 | BLOCK·INSERT (속성·동적 블록은 중급) |
| 레이아웃 | MVIEW(뷰포트), 축척 |
| 노트·라벨 | MTEXT, STYLE, **MLEADER(다중 지시선)**·MLEADERSTYLE |
| 치수 | DIM, DIMROTATED, **DIMSTYLE(치수 스타일)** |
| 출력 | PAGESETUP, PLOT |

입문~중급 강좌들의 공통 추가 주제(검색 요약): 배열(ARRAY), 그립 편집, 빠른 선택, 템플릿, **외부 참조(XREF)**, 표(TABLE)·필드, 그룹, **주석 축척(annotative)**, 매개 변수 구속(2D), 시트 세트, PDF 일괄 출력(PUBLISH).

---

## 2. 강좌에 안 나오는 기능 (최근 1~2년 포함)

| 프로그램 | 기능 |
|---|---|
| Fusion | 스케치 **끝낼 때 자동 구속(Finish with AutoConstrain)**, 중점 선, 미러가 중심선을 자동 선택, **자동 모델링(형상 후보 자동 생성)**, **도면 자동화**(자동 치수·자동 뷰, 템플릿에 자리 표시 뷰·표), 구성 표를 도면에, 표면 질감 기호 ISO 21920, 생성형 설계, 시뮬레이션, CAM, 전자 설계 |
| Onshape | **Variable Studio**(변수 모음, CSV에서 변수 가져오기), **구성(Configurations)**·폴더 단위 끄기 구성, 맥락 관리자(Context Manager), 회전의 끝 조건(다음 면까지·부품까지·점까지·면까지), 반사 분석, **무게 중심 계속 표시**, ISO 21920 표면 기호, **주석 복제(머신러닝으로 뷰 사이 주석 옮기기)**, MBD에서 도면 자동, 비동기 시뮬레이션, AI Advisor(도움말 AI), 맞춤 표준 부품 라이브러리, 실시간 협업·따라 보기(Follow mode)·댓글, 성능 패널, 설명 그림 검색 |
| Shapr3D | **적응형 화면(고른 것에 맞는 도구를 그 자리에)**, **터치만으로 모델링(iPad·iPhone)**, 펜+손 두 손 작업, **매개 변수 카드(화면 위 변수)**, 직접 모델링과 이력 모델링을 함께, 이력 단계 합치기, X-ray 보기, 동적 단면 보기·**단면으로 간섭 검사**, 측정 모드, 곡면 분석, **나사 도구**(규격·피치·공차), 파이프 도구, 채우기(Fill), 감싸 새기기(Wrap Emboss), 기본 도형, 브리지·교차 곡선, **슬라이서 직접 내보내기(다색 3MF)**, SVG·3MF·OBJ 가져오기, 초안(Drafts), 프로젝트 버전·링크 공유, 생성형 AI 렌더, Vision Pro |
| OpenSCAD | **Manifold 엔진 기본값(2025-08, 렌더가 크게 빨라짐)**, 색 있는 3MF 내보내기, 웹 놀이터(openscad playground), BOSL2 같은 큰 라이브러리(부착·나사·기어) |
| AutoCAD | **파일 열기 최대 11배·시작 4배 빨라짐(2026)**, **Smart Blocks: 도면에서 블록 후보를 AI로 찾아 바꾸기**, 마크업 가져오기·도우미(PDF·사진 수정 지시 → 명령), Trace(원본을 안 건드리는 검토 층), **활동 기록(누가 언제 무엇을 바꿨나)**, Count(블록 개수 세기), 도면 비교, 여러 사람 동시 편집(2026.1) |

---

## 3. 우리 앱과 비교 (2026-12, 14단계까지)

✅ 있음 · 🟡 일부 · ❌ 없음 · (n) = 로드맵 단계

| 분야 | 다섯 프로그램이 공통으로 가진 것 | 우리 |
|---|---|---|
| 스케치 도형 | 선·원·호·사각형·다각형·장공·**스플라인·타원·글자·점** | 🟡 선·원·사각형·다각형(원호 섞인 외곽)·장공. **스플라인·타원·글자·점 없음** |
| 스케치 편집 | **트림·연장·오프셋·스케치 필렛/모따기·스케치 패턴·변환·미러** | 🟡 모서리 R/C·대칭 복사·배열(도형 단위). **트림·연장·오프셋 없음** |
| 스케치 참조 | 모델 모서리 투영(Use/Project)·교차, DXF/SVG/사진 넣기 | 🟡 사진 밑그림·3D 밑그림에 붙기. **투영 선을 스케치 도형으로 / DXF·SVG 넣기 없음** |
| 구속 | 12~16종, 자동 구속(그릴 때 추론), 완전 정의 색 | 🟡 16종·자유도·충돌 안내 ✅. **그릴 때 자동 추론·끝낼 때 자동 구속 약함** |
| 기준 형상 | 기준면(각도·세 점·접선·중간면)·기준축·점 | ❌ (기본 평면 + 거리, 부품 면만) |
| 솔리드 피처 | 돌출·회전·스윕·로프트·필렛·모따기·쉘·구배·구멍·패턴·미러 | ✅ (13단계) |
| 끝 조건 | 거리·양쪽·끝까지·**다음 면까지·면/점까지·오프셋** | 🟡 거리·양쪽·끝까지. 회전은 각도만 |
| 더 있는 피처 | **기본 도형, 코일·나선, 리브, 나사(모델링·외관), 엠보스·감싸기, 두께 주기, 분할, 결합(바디 불리언), 크기 조절** | ❌ |
| 여러 바디·컴포넌트 | 한 부품 안 여러 바디, 바디 ↔ 컴포넌트 | ❌ (부품마다 바디 하나) |
| 직접 편집 | **면 옮기기·오프셋·바꾸기·지우기, 누르고 당기기** — 가져온 STEP 고치기에 필수 | ❌ |
| 곡면 | 경계·채우기·로프트 곡면·두께·트림·곡선망·연속성 | ❌ |
| 조각(T-스플라인)·메쉬 | Fusion Form, 메쉬 → 솔리드 | ❌ (15~16단계) |
| 매개 변수 | 변수·식 ✅ / **구성(한 부품의 여러 크기)·변수 표(CSV)·구동 스케치** | 🟡 변수·식만 |
| 조립 | 메이트/조인트·관계(기어 등)·간섭·분해도·이름 붙인 위치·표준 부품(볼트) | ❌ (19단계) |
| 판금·프레임 | 판금(플랜지·전개도)·용접 구조 | ❌ (21단계) |
| 검사 | **3D 단면 보기**, 측정(3D), 질량·무게 중심 ✅, 간섭, 곡률·반사 분석 | 🟡 무게·무게 중심, 2D 측정. **3D 단면·3D 측정 없음** |
| 도면 | 뷰·단면·상세·보조 ✅, 공차·GD&T ✅, 부품표 ✅, PDF ✅ / **정렬·부분 단면, 크롭·브레이크 뷰, 직렬·기준 치수, 구멍 표, 개정 표, 풍선, 용접 기호, 자동 뷰 배치 템플릿, 주석 복제** | 🟡 대부분 ✅ (14단계). 오른쪽 굵은 글씨는 없음 |
| 2D 제도(AutoCAD식) | 명령줄·단축 명령·**객체 스냅/추적**·레이어·**블록**·해칭·다중 지시선·치수 스타일·레이아웃 뷰포트·외부 참조 | 🟡 명령 찾기·단축키 ✅, 스냅 일부. **레이어·블록·해칭(제도판)·DXF 편집·치수 스타일 없음** |
| 코드·스크립트 | OpenSCAD 언어, FeatureScript, API | ❌ (24단계 플러그인) |
| 매개 변수 화면 | OpenSCAD Customizer(슬라이더·목록 자동), Shapr3D 매개 변수 카드 | 🟡 변수 칸(글자 입력) |
| 데이터 관리 | 버전 ✅·비교 🟡 / **가지(branch)·합치기, 출시(Release)·개정 번호, 사용처(Where used)** | 🟡 버전·요약 비교 |
| 협업 | 링크 공유·실시간 편집·댓글·따라 보기·활동 기록 | ❌ (23~24단계) |
| 표현 | 외관·재질·데칼·렌더·AR | 🟡 재질(무게용)만 (17·20단계) |
| 제조 출력 | **3MF(다색)·슬라이서 직접 보내기**, CAM, CNC용 DXF | 🟡 STL·STEP·DXF·DWG (21단계) |
| 가져오기 | STEP·IGES·Parasolid·DXF·DWG·SVG·OBJ·3MF·이미지·PDF | 🟡 STEP·STL·이미지·PDF(인식 실험) |
| 터치·펜 | Shapr3D: 터치만으로 모델링, 펜+손, 적응형 화면 | 🟡 도면 화면 확대·이동만 (12단계). 3D·스케치는 마우스 중심 |
| AI | 자동 모델링·자동 치수·주석 복제·스마트 블록·마크업 도우미·AI 렌더·도움말 AI | 🟡 자동 치수(규칙) ✅, AI 검토(실험) — R2에서 방향 결정 |

---

## 4. 새로 넣을 기능 후보

**우선순위 기준**: ① 다섯 프로그램 중 셋 이상이 강좌 앞부분에서 가르침(= 사용자가 당연히 기대함) ② 이미 있는 단계(부품 설계·도면)를 완성함 ③ 뒤 단계(조립·제조·게임)의 바탕이 됨.

### 4.1 높음 — 입문 강좌 1~10강에 나오는데 우리에게 없는 것

| 후보 | 근거 | 맞는 곳 |
|---|---|---|
| **스케치: 트림·연장·오프셋·스플라인·타원·점·글자·스케치 필렛/모따기·스케치 패턴** | 다섯 곳 모두 기본, Fusion 2·3·7일, Shapr3D 스케치 메뉴 22종, Onshape 스케치 54쪽, AutoCAD 수정 명령 | 부품 설계 보완 (새 단계) |
| **모델 모서리를 스케치로 투영(Use/Project)·교차** | Fusion 1일부터 사용(쓰임 11회), Onshape Use·Intersection, Shapr3D Project as Sketch | 〃 (아이디어 함에 있음) |
| **기준면·기준축** (각도·세 점·접선·중간면·오프셋) | Fusion 4·6·14일, Shapr3D Construct 메뉴, Onshape Plane | 〃 (아이디어 함에 있음) |
| **기본 도형**(상자·원통·구·원환·원뿔) | Fusion 9일, Shapr3D 26.220, OpenSCAD 1장 | 〃 |
| **코일·나선, 나사(모델링·외관 나사)** | Fusion 4·6·9·12일, Shapr3D 나사 도구, Onshape Helix·외부 나사 | 〃 + 도면 나사 표시 |
| **엠보스·감싸 새기기, 3D 글자** | Fusion 7일, Shapr3D Wrap Emboss, OpenSCAD text | 〃 |
| **끝 조건 확장**: 다음 면까지·면/점까지·오프셋, 회전에도 | Onshape 2026-01 회전 끝 조건, Fusion·Shapr3D | 기존 돌출·회전 다듬기 |
| **여러 바디 + 바디 불리언(결합·분할·교차)** | Fusion 13·21·22일(몰드), Shapr3D 불리언·Split Body, Onshape Boolean·Split | 조립(19) 전에 꼭 필요 |
| **3D 단면 보기 + 3D 측정** | Fusion 11일 Section Analysis, Shapr3D 동적 단면·간섭, Onshape 측정 | 검사 |
| **사진·SVG·DXF를 스케치에 넣기** | Fusion 2일 캔버스·10일 SVG, Shapr3D SVG·DXF·이미지, Onshape DWG/DXF 넣기 | 가져오기 (이미지는 있음) |
| **메쉬(STL) → 솔리드 변환** | Fusion 18일, Shapr3D STL 역설계 | 6단계(가져오기) 다듬기 / 16단계 |

### 4.2 중간 — 중급 강좌·여러 프로그램에 있고 우리 방향과 맞는 것

| 후보 | 근거 |
|---|---|
| **직접 편집**: 면 옮기기·오프셋·바꾸기·지우기, 누르고 당기기 | Shapr3D의 핵심, Onshape Direct editing 강좌, Fusion Press Pull·Replace Face. 가져온 STEP 부품을 고칠 길 |
| **구성(Configurations)·변수 표(CSV)** | Onshape 구성 학습 경로·Variable Studio, Fusion 19일(매개 변수 상자), Shapr3D 설정 가능한 선반. “M6·M8·M10 볼트를 한 부품으로” |
| **Customizer식 변수 화면**: 범위·단계·목록을 주면 슬라이더·고르기 칸 자동, 프리셋 저장 | OpenSCAD Customizer, Shapr3D 매개 변수 카드 |
| **자동 구속**: 그리는 동안 추론(수평·일치·접선), 끝낼 때 남은 것 자동 | Onshape automatic inferencing, Fusion Finish with AutoConstrain(2026) |
| **곡면 기초**: 경계 곡면·채우기·두께 주기·곡면 트림, 곡률 연속성 | Onshape·Shapr3D 곡면 강좌, Fusion 25일 |
| **고급 필렛**: 가변·비대칭·부분·일정 폭·코드 필렛, 필렛 넘침 | Onshape 필렛 강좌 6개, Shapr3D 코드 필렛 |
| **리브·웹·두께 주기·크기 조절** | Fusion 1일 리브, Onshape Rib·Thicken, Shapr3D Scale |
| **도면 추가**: 정렬·부분 단면, 크롭·브레이크 뷰, 직렬·기준 치수, 치수 끊기, **구멍 표, 개정 표, 풍선**, 용접 기호, 도면 템플릿(자리 표시 뷰·표), 중심 표시 패턴, 서식 복사 | Onshape 도면 강좌 20여 개, Fusion 도면 명령 참조 |
| **3MF(다색) 내보내기·슬라이서로 보내기** | Shapr3D 26.120~26.170, OpenSCAD 색 3MF |
| **가지(branch)·합치기, 개정·출시** | Onshape 데이터 관리 경로 |
| **2D 제도 강화(AutoCAD 사용자용)**: 객체 스냅·극좌표/객체 추적, 명령줄(단축 명령 입력), 레이어, 블록(재사용 기호), 해칭, DXF 열어서 고치기 | AutoCAD 12주제 전부. 지금 우리 2D는 “3D를 만들기 위한 스케치”라 순수 2D 제도는 약함 |

### 4.3 낮음 — 로드맵 뒤 단계에 이미 들어 있거나 결정이 먼저 필요한 것

- 조립(메이트·관계·간섭·분해도·이름 붙인 위치·표준 부품) → 19단계, 판금·프레임 → 21단계, T-스플라인 조각·메쉬 → 15~16단계, 렌더·데칼·AR → 17·20단계, 애니메이션 → 22단계
- 코드로 모델링(OpenSCAD식 스크립트·FeatureScript식 사용자 피처) → 24단계(플러그인)와 묶기
- 협업(링크 공유·실시간 편집·댓글·활동 기록) → 23~24단계
- AI(자동 모델링·주석 복제·스마트 블록·마크업 도우미·AI 렌더) → R2 결정 뒤
- 시뮬레이션·CAM·전자(PCB) → 로드맵에 없음, 넣을지 결정 필요

---

## 5. 이미 있는 기능 중 더 좋게 다듬을 것

| 우리 기능 | 다른 프로그램에서 본 더 나은 점 | 다듬을 내용 |
|---|---|---|
| 스케치 구속 | Shapr3D 완전 정의 초록·부족 파랑, Fusion 자동 구속, Onshape 추론 | 그릴 때 추론 표시, “끝낼 때 자동 구속”, 정의 상태 색을 한눈에 |
| 피처 목록 | Shapr3D 이력 단계 합치기·정리, Onshape 폴더·폴더 단위 끄기 구성, Fusion 타임라인 그룹 | 피처 묶기(폴더), 여러 개 한꺼번에 끄기, 단계 합치기 |
| 끊어진 참조 | Onshape 검사·수리 도구 강좌, Shapr3D “이력의 끊어진 의존성 고치기” | 오류 피처에서 “다시 고르기” 바로 가기, 무엇이 끊겼는지 그림으로 |
| 구멍 피처 | Fusion 6일 나사, Shapr3D 나사 도구, Onshape 외부 나사·구멍 표 | 외관 나사 표시(3D·도면), 외부 나사, 도면 구멍 표 |
| 패턴 | Onshape 곡선 패턴·스케치 패턴, Fusion 경로 패턴 | 경로를 따라 패턴, 스케치 안 패턴, 패턴에서 몇 개 빼기 |
| 돌출·회전 | Onshape 회전 끝 조건(2026), 돌출 “다음 면까지” | 끝 조건 늘리기, 테이퍼(구배) 돌출 |
| 변수 칸 | OpenSCAD Customizer, Shapr3D 매개 변수 카드, Onshape CSV 가져오기 | 슬라이더·범위·목록, 화면 위 카드, CSV 가져오기·내보내기 |
| 측정 | Shapr3D 측정 모드, Onshape 측정·질량 특성, 무게 중심 계속 표시 | 3D 측정(면·모서리·점 사이), 무게 중심 켜 두기 |
| 3D 보기 | Shapr3D X-ray·와이어프레임 실루엣, 방향 큐브, **저장한 보기 방향**, 동적 단면 | 단면 보기, X-ray, 보기 저장 |
| 도면 자동 치수 | Fusion 2026 “단계별로 안내하는 자동 치수”, Onshape 주석 복제 | 자동 치수를 한 번에가 아니라 뷰·형상 단위로 제안·받기 |
| 도면 양식 | Fusion 템플릿(자리 표시 뷰·부품표), Onshape 맞춤 템플릿·서식 복사 | 사용자 템플릿 저장(표제란·뷰 배치·설정) |
| 명령 찾기·단축키 | AutoCAD 명령줄(단축 명령 L·C·TR), Fusion S키 도구 상자·마킹 메뉴 | 명령 찾기에 짧은 별칭 입력, 자주 쓰는 도구 상자 |
| 터치 | Shapr3D 터치만으로 모델링·펜+손·적응형 화면 | 3D·스케치에도 터치 조작, 고른 것에 맞는 도구를 그 자리에(적응형 도구 줄) |
| 가져온 STEP | Shapr3D·Onshape는 가져온 모델을 직접 편집으로 고침 | 직접 편집(4.2)과 함께 |
| 내보내기 | Onshape 일괄 내보내기 이름 규칙, Shapr3D 슬라이서 직접 | 여러 부품 한 번에, 3MF |
| 속도 | AutoCAD 2026 열기 11배, OpenSCAD Manifold | 큰 문서 열기·3D 계산 시간 재기 (R6) |
| 학습 | 다섯 곳 모두 “예제 따라 하기” 강좌가 앱 안·사이트에 | 앱 안 따라 하기(첫 부품·도면 만들기 튜토리얼), 예제 문서 늘리기 |

---

## 6. 계획표를 만들 때 정해야 할 것

> **정함 (2026-12-15)**: [ROADMAP](../ROADMAP.md)을 15단계부터 다시 짰다 — 결정 36~40. 1 → 예(15~18), 2 → 17단계, 3 → 21단계에서 DXF 편집까지, 4 → 예(20단계), 5 → 31단계(변수 화면은 18단계), 6 → 연구 R8.
> 이 문서의 단계 번호(19 조립, 21 제조 등)는 다시 짜기 **전** 번호다.

1. **부품 설계 보완 단계를 따로 둘지**: 4.1의 스케치·기준면·기본 도형·코일·나사·엠보스·여러 바디·3D 단면은 입문 강좌 1~15일 분량인데 우리에게 없다. 게임 트랙(15단계)보다 먼저 할지.
2. **직접 편집을 언제**: 가져온 STEP 고치기와 Shapr3D식 빠른 모델링의 바탕. 형상 엔진(OpenCascade)으로 가능.
3. **2D 제도(AutoCAD식)를 얼마나**: 지금은 “3D를 위한 스케치 + 자동 도면”. DXF를 열어 고치는 순수 2D 제도 사용자까지 받을지.
4. **조립(19단계)을 게임 트랙보다 앞당길지**: 여러 바디·컴포넌트가 먼저 필요.
5. **코드 모델링(OpenSCAD식)**: 플러그인(24단계)과 묶을지, 변수 화면(Customizer식)만 먼저 할지.
6. **시뮬레이션·CAM·PCB**: 로드맵에 넣을지 뺄지.

---

## 7. 출처

- Fusion: [Learn Autodesk Fusion in 30 Days 2026 — 공식 강좌 목록](https://productdesignonline.com/learn-autodesk-fusion-360-in-30-days-official-course/), [Day 4](https://productdesignonline.com/learn-autodesk-fusion-in-30-days-2026-day-4/)·[Day 13](https://productdesignonline.com/learn-autodesk-fusion-in-30-days-2026-day-13/) 등 1~15일 강의 글, [도면 작업 공간 참조](https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/DWG-REF-DRAWING-TAB.htm), [솔리드 수정 도구](https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/SLD-MODIFY-SOLID-BODY.htm), [2026 릴리스 노트](https://help.autodesk.com/cloudhelp/ENU/Fusion-ReleaseNotes/files/FIC-REL-NOTES-INC.htm), [2026 로드맵](https://www.autodesk.com/products/fusion-360/blog/fusion-roadmap-2026/)
- Onshape: [Learning Center](https://learn.onshape.com/) (사이트맵의 강좌·학습 경로), [CAD Basics 경로](https://learn.onshape.com/learning-paths/introduction-to-cad), [도움말](https://cad.onshape.com/help/) (사이트맵 538쪽), [2026-11-20 개선](https://forum.onshape.com/discussion/32165/improvements-to-onshape-november-20th-2026), [2026-04-03 개선](https://forum.onshape.com/discussion/30636), [회전 끝 조건(1.209)](https://www.onshape.com/en/resource-center/what-is-new/link-part-studio-context-assembly-named-positions-adaptive-cutting-cam-studio-end-conditions-revolve)
- Shapr3D: [도움말 센터](https://support.shapr3d.com/hc/en-us) (사이트맵 436쪽), [Video tutorials](https://support.shapr3d.com/hc/en-us/articles/12208897524380-Video-tutorials), [26.220](https://discourse.shapr3d.com/t/26-220-new-modeling-tools-expanded-import-support-and-workflow-improvements/42821), [26.210 나사 도구](https://discourse.shapr3d.com/t/26-210-introducing-the-thread-tool-new-sketch-tools-expanded-import-support-and-workflow-improvements/42641), [이력 기반 매개 변수 모델링](https://www.shapr3d.com/blog/shapr3d-history-based-parametric-modeling), [Apple: Behind the Design](https://developer.apple.com/news/?id=i6qdbzn9), [AEC Magazine 리뷰](https://aecmag.com/cad/review-shapr3d/)
- OpenSCAD: [OpenSCAD Tutorial (Wikibooks)](https://en.wikibooks.org/wiki/OpenSCAD_Tutorial), [CheatSheet](https://openscad.org/cheatsheet/), [User Manual](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual), [Customizer](https://files.openscad.org/documentation/manual/Customizer.html), [Manifold 기본값 소식](https://lists.openscad.org/empathy/thread/TMJEJCZINIJNYJX2YF7IDNBAPQY66KIF)
- AutoCAD: [Hitchhiker's Guide to AutoCAD Basics](https://help.autodesk.com/cloudhelp/2019/ENU/AutoCAD-LT/files/GUID-2AA12FC5-FBB2-4ABE-9024-90D41FEB1AC3.htm), [What's New in AutoCAD 2026](https://help.autodesk.com/cloudhelp/2026/ENU/AutoCAD-WhatsNew/files/GUID-FAB1960D-49C1-4A12-B128-5511F7889AB9.htm), [AutoCAD 2026 소개](https://www.autodesk.com/blogs/autocad/autocad-2026/), [AutoCAD 2026.1](https://www.autodesk.com/blogs/autocad/autocad-2026-1/)

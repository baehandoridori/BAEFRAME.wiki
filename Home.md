<p align="center">
  <img src="https://raw.githubusercontent.com/baehandoridori/BAEFRAME/main/renderer/assets/logo/baeframe.png" alt="BAEFRAME Logo" width="400"/>
</p>

<h1 align="center">BAEFRAME</h1>

<p align="center">
  <b>애니메이션 스튜디오를 위한 비디오 리뷰 & 피드백 도구</b><br/>
  <i>프레임 단위로 정확하게. 그림으로 직관적으로. 링크 하나로 간편하게.</i>
</p>

<p align="center">
  <a href="https://baeframe.vercel.app">웹 뷰어</a> ·
  <a href="시작하기">시작하기</a> ·
  <a href="기능-상세">기능 상세</a> ·
  <a href="아키텍처">아키텍처</a> ·
  <a href="웹-뷰어">웹 뷰어 문서</a>
</p>

---

## BAEFRAME이란?

**BAEFRAME**은 [스튜디오 장삐쭈](https://www.youtube.com/@Jangbbijju) 팀 내부에서 사용하는 영상 리뷰 도구입니다.

> **BF** = **B**ae**F**rame = **B**est **F**riend
> 작업자들의 베스트 프렌드가 되고 싶은 마음으로 만들었습니다.

### 해결하는 문제

| 기존 방식 | BAEFRAME |
|-----------|----------|
| 자리까지 가서 말로 설명 | 화면에 직접 그리며 설명 |
| 스레드에 타임코드 적고 스크린샷 찍기 | 프레임에서 바로 댓글 + 그림 |
| Frame.io 등 유료 도구 | 자체 개발 무료 도구 |
| 피드백 위치를 텍스트로 설명 | 타임라인 마커로 정확한 위치 |

### 프로젝트 현황

| 항목 | 수치 |
|------|------|
| 버전 | v1.1.0-beta |
| 개발 기간 | 2024.12.23 ~ (진행 중) |
| 커밋 수 | 680+ |
| PR 수 | 102+ |
| 개발자 | 배한솔 (+ Claude Code AI 협업) |

### 핵심 기능

| 재생 | 댓글 | 그리기 | 공유 |
|:--:|:--:|:--:|:--:|
| 프레임 단위 탐색 | 마커로 피드백 | 영상 위에 직접 그리기 | 링크 복사 → 슬랙 |
| 구간 반복 (I/O/L) | 이미지 첨부 | 다중 레이어 | 웹 뷰어 지원 |
| mpv 기반 정밀 제어 | 스레드 답글 | 어니언 스킨 | baeframe:// 프로토콜 |

| 타임라인 | 스플릿 뷰 | 실시간 협업 | Windows 통합 |
|:--:|:--:|:--:|:--:|
| 줌/스크롤 | 두 영상 비교 | Liveblocks 기반 | 우클릭 메뉴 통합 |
| 마커/키프레임 표시 | 오버레이 비교 (와이프) | 댓글/그리기 동기화 | MSIX 패키징 |

---

## 개발 문서

상세 개발 문서는 GitHub 저장소의 [`docs/`](https://github.com/baehandoridori/BAEFRAME/tree/main/docs) 폴더에 있습니다.

| 문서 | 설명 |
|------|------|
| [시스템 아키텍처](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/architecture.md) | 프로세스 구조, IPC 통신, 데이터 흐름 |
| [.bframe 스키마](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/bframe-schema.md) | 파일 포맷 명세, ER 다이어그램, 마이그레이션 |
| [모듈 가이드](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/modules.md) | 21개 renderer 모듈 역할 및 의존 관계 |
| [개발 로드맵](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/roadmap.md) | 마일스톤, 알려진 이슈, 향후 계획 |
| [웹 뷰어](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/web-viewer.md) | 웹 버전 아키텍처, Vercel 배포 |
| [실시간 협업](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/collaboration.md) | Liveblocks Broadcast 기반 동기화 |
| [Windows 통합](https://github.com/baehandoridori/BAEFRAME/blob/main/docs/integration.md) | 우클릭 메뉴 설치/진단/팀배포 |

---

## 기술 스택

| 구성 요소 | 기술 |
|-----------|------|
| 앱 프레임워크 | Electron 28 |
| 비디오 플레이어 | mpv |
| UI | Vanilla JS + Canvas API |
| 실시간 협업 | Liveblocks (@liveblocks/client 2.0) |
| 데이터 저장 | .bframe JSON (Google Drive 동기화) |
| 웹 뷰어 | HTML5 + Google Drive API (Vercel 배포) |
| 코덱 변환 | FFmpeg (H.264 트랜스코딩) |
| 캐시 DB | sql.js (SQLite WebAssembly) |

---

<p align="center">
  <b>BAEFRAME</b> - 작업자들의 베스트 프렌드
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/baehandoridori/BAEFRAME/main/BFRAME_PNG.png" alt="BAEFRAME Logo" width="200"/>
</p>

<h1 align="center">🎬 BAEFRAME</h1>

<p align="center">
  <b>애니메이션 스튜디오를 위한 비디오 리뷰 & 피드백 도구</b><br/>
  <i>"자리에서 일어나지 않아도, 화면을 직접 보여주며 설명하는 것처럼"</i>
</p>

<p align="center">
  <a href="https://baeframe.vercel.app">🌐 Web Viewer</a> ·
  <a href="시작하기">🚀 시작하기</a> ·
  <a href="기능-상세">✨ 기능 상세</a> ·
  <a href="아키텍처">🔧 아키텍처</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Electron-28.0.0-47848F?logo=electron" alt="Electron"/>
  <img src="https://img.shields.io/badge/mpv-Player-6C50FF" alt="mpv"/>
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License"/>
  <img src="https://img.shields.io/badge/Status-Active%20Development-brightgreen" alt="Status"/>
</p>

---

## 🌟 프로젝트 소개

### 왜 BAEFRAME을 만들었나요?

[**스튜디오 장삐쭈**](https://www.youtube.com/@Jangbbijju)는 15~20명 규모의 애니메이션 제작 팀입니다. 매일같이 수십 개의 영상 컷에 대한 피드백이 오가지만, 기존 방식에는 많은 한계가 있었습니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                     😫 기존 방식의 문제점                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   💬 "야, 3컷에서 팔이 이상해"                                    │
│   ❓ "어디요?"                                                    │
│   💬 "3컷... 거기 있잖아... 캐릭터가 뛰는 장면"                    │
│   🚶 감독이 자리까지 걸어감                                       │
│   👆 "이거! 여기서 팔 궤적이..."                                   │
│                                                                 │
│   → 집중도 끊김, 시간 낭비, 반복되는 비효율                        │
└─────────────────────────────────────────────────────────────────┘
```

Frame.io나 SyncSketch 같은 훌륭한 도구들이 있지만, 비용 문제와 우리 팀 워크플로우에 맞지 않는 점이 아쉬웠습니다.

> **그래서 우리가 직접 만들기로 했습니다.**

---

## ✨ BAEFRAME의 특별한 점

```mermaid
mindmap
  root((BAEFRAME))
    💰 비용
      자체 개발
      서버리스 아키텍처
      Google Drive 활용
    ⚡ 성능
      로컬 파일 즉시 재생
      1~2GB 대용량 지원
      프레임 단위 탐색
    🎯 워크플로우
      Slack 원클릭 공유
      팀 환경에 최적화
      지속적 피드백 반영
    📱 접근성
      데스크톱 앱
      웹 뷰어
      모바일 지원
```

### 💡 핵심 가치

| 가치 | 기존 도구 | BAEFRAME |
|:---:|:---:|:---:|
| **💰 비용** | 월 $15~49/인 | **무료** |
| **🎬 대용량 파일** | 업로드 대기 | **즉시 재생** |
| **🔧 커스터마이징** | 제한적 | **완전 자유** |
| **💬 팀 연동** | 별도 설정 | **Slack 원클릭** |

---

## 🎯 핵심 기능

### 📍 타임라인 마커 시스템

영상의 정확한 프레임에 마커를 찍고 코멘트를 남깁니다.

```mermaid
gantt
    title 타임라인 마커 예시
    dateFormat X
    axisFormat %s

    section 마커
    🔴 손 위치 수정    :milestone, 5, 0
    🟡 타이밍 조정     :milestone, 12, 0
    🟢 궤적 확인       :milestone, 28, 0
    🔵 표정 개선       :milestone, 35, 0
    
    section 재생
    재생 구간         :0, 40
```

### 🎨 화면 위 스케치

영상 위에 직접 그림을 그려 **수정 포인트를 명확하게** 전달합니다.

- ✏️ **펜 도구**: 자유로운 드로잉
- ➡️ **화살표**: 방향 및 움직임 표시  
- 🎨 **색상 팔레트**: 빨강, 노랑, 초록, 파랑, 흰색
- 📐 **프레임별 저장**: 각 프레임에 독립적으로 저장

### 🔗 Slack 원클릭 공유

`baeframe://` 프로토콜로 링크 클릭만으로 바로 해당 영상의 해당 프레임으로 이동합니다.

```mermaid
sequenceDiagram
    participant 감독
    participant Slack
    participant 애니메이터
    
    감독->>감독: BAEFRAME에서 링크 복사
    감독->>Slack: 📎 baeframe://경로/영상.mp4
    Slack->>애니메이터: 알림
    애니메이터->>애니메이터: 링크 클릭
    Note over 애니메이터: BAEFRAME 자동 실행<br/>해당 영상 로드
```

### 🌐 웹 뷰어 & 모바일 지원

앱 설치 없이 **브라우저에서 바로 확인**할 수 있습니다.

👉 **[baeframe.vercel.app](https://baeframe.vercel.app)** 에서 지금 바로 체험해보세요!

---

## 🚀 빠른 시작

### 데스크톱 앱 설치

```bash
# 1. 레포지토리 클론
git clone https://github.com/baehandoridori/BAEFRAME.git
cd BAEFRAME

# 2. 의존성 설치
npm install

# 3. 실행
npm start
```

### 웹 뷰어 (설치 없이)

1. [baeframe.vercel.app](https://baeframe.vercel.app) 접속
2. Google Drive 영상 URL 입력
3. 바로 리뷰 시작! 🎉

---

## 📚 문서 목차

| 📄 페이지 | 📝 설명 |
|:---|:---|
| [🏠 **Home**](Home) | 프로젝트 소개 (현재 페이지) |
| [🚀 **시작하기**](시작하기) | 설치 방법, 기본 사용법, 단축키 |
| [✨ **기능 상세**](기능-상세) | 모든 기능 상세 설명 |
| [🌐 **웹 뷰어**](웹-뷰어) | 웹 뷰어 사용법, Google Drive 연동 |
| [🔧 **아키텍처**](아키텍처) | 기술 스택, 동작 원리, 폴더 구조 |

---

## 🎬 실제 워크플로우

### 시나리오: 원격 피드백

```mermaid
sequenceDiagram
    autonumber
    participant 🎨 애니메이터
    participant 💬 Slack
    participant 🎬 감독
    
    🎨 애니메이터->>🎨 애니메이터: 영상 출력 완료
    🎨 애니메이터->>🎨 애니메이터: BAEFRAME으로 열기
    🎨 애니메이터->>🎨 애니메이터: "웹 링크 복사"
    🎨 애니메이터->>💬 Slack: 링크 공유
    💬 Slack->>🎬 감독: 알림
    🎬 감독->>🎬 감독: 링크 클릭 → 웹/앱에서 확인
    🎬 감독->>🎬 감독: 마커 + 스케치로 피드백
    🎬 감독->>💬 Slack: 피드백 완료 알림
    💬 Slack->>🎨 애니메이터: 알림
    🎨 애니메이터->>🎨 애니메이터: 피드백 확인 후 수정
```

---

## 🛠️ 기술 스택

| 구성 요소 | 기술 | 설명 |
|:---|:---|:---|
| **앱 프레임워크** | Electron 28+ | 데스크톱 앱 |
| **비디오 플레이어** | mpv | MOV/PNG 시퀀스 지원 |
| **UI** | Vanilla JS + Canvas | 의존성 최소화 |
| **데이터 저장** | `.bframe` JSON | 리뷰 데이터 파일 |
| **클라우드** | Google Drive API | 서버리스 동기화 |
| **웹 뷰어** | Vercel | 정적 호스팅 |

---

## 👥 만든 사람들

<table>
  <tr>
    <td align="center">
      <b>스튜디오 장삐쭈</b><br/>
      <sub>애니메이션 제작 팀</sub><br/>
      <sub>15~20명이 매일 사용하며 검증</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <b>🎬 더 나은 애니메이션 제작을 위해, BAEFRAME과 함께하세요!</b>
</p>

<p align="center">
  <a href="https://github.com/baehandoridori/BAEFRAME">⭐ GitHub</a> ·
  <a href="https://baeframe.vercel.app">🌐 Web Viewer</a> ·
  <a href="시작하기">🚀 시작하기</a>
</p>
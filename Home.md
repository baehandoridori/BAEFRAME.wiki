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
  <a href="아키텍처">📐 아키텍처</a>
</p>

---

## 🤔 왜 BAEFRAME을 만들었나요?

애니메이션 제작 현장에서는 매일 수많은 피드백이 오갑니다. 하지만 기존 방식들에는 명확한 한계가 있었습니다.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TB
    subgraph problem["❌ 기존 피드백 방식의 문제점"]
        direction TB
        p1["💬 채팅/메신저"]
        p1_desc["'저번에 말한 그 장면 있잖아...'<br/>맥락이 사라지고 혼란 발생"]
        
        p2["📧 이메일"]
        p2_desc["'첨부 파일 3번째 영상 02:31 부근'<br/>찾아보는 데만 10분 소요"]
        
        p3["📞 대면/화상"]
        p3_desc["'지금 화면 공유할게요'<br/>일정 맞추기가 더 큰 일"]
        
        p4["💰 Frame.io/SyncSketch"]
        p4_desc["월 $25~50/인<br/>20명 팀 = 연간 $6,000~12,000"]
        
        p1 --> p1_desc
        p2 --> p2_desc
        p3 --> p3_desc
        p4 --> p4_desc
    end
    
    subgraph solution["✅ BAEFRAME의 해결책"]
        direction TB
        s1["🎯 정확한 위치"]
        s1_desc["타임라인 + 화면 좌표로<br/>피드백 지점을 정확히 특정"]
        
        s2["🔗 링크 공유"]
        s2_desc["링크 하나로 즉시 확인<br/>설치 없이 브라우저에서 재생"]
        
        s3["⏰ 비동기 협업"]
        s3_desc["시간대가 달라도<br/>원하는 때에 피드백 확인"]
        
        s4["💸 무료"]
        s4_desc["Google Drive 연동<br/>추가 비용 없이 사용"]
        
        s1 --> s1_desc
        s2 --> s2_desc
        s3 --> s3_desc
        s4 --> s4_desc
    end
    
    problem --> |"BAEFRAME"| solution
```

> **그래서 우리가 직접 만들기로 했습니다.**

---

## ✨ BAEFRAME의 특별한 점

```mermaid
%%{init: {'theme': 'neutral'}}%%
mindmap
  root((BAEFRAME))
    💰 비용
      자체 개발
      서버리스 아키텍처
      Google Drive 활용
    ⚡ 성능
      mp4 스트리밍 최적화
      빠른 로딩
      끊김 없는 재생
    🎯 정확성
      타임라인 마커
      화면 위 스케치
      프레임 단위 피드백
    🔗 접근성
      브라우저 기반
      설치 불필요
      링크만으로 공유
    🔒 보안
      Google OAuth
      팀 단위 권한 관리
      비공개 영상 보호
```

---

## 🎥 실제 사용 흐름

```mermaid
%%{init: {'theme': 'neutral'}}%%
sequenceDiagram
    participant A as 🎨 애니메이터
    participant B as 📁 BAEFRAME
    participant S as 💬 Slack
    participant D as 👔 감독

    A->>B: 영상 출력 완료
    A->>B: BAEFRAME으로 열기
    A->>B: 웹 링크 복사
    A->>S: Slack에 링크 공유
    S->>D: 감독에게 알림
    D->>B: 링크 클릭 → 웹/앱에서 확인
    D->>B: 마커 + 스케치로 피드백
    D->>S: Slack에 피드백 완료 알림
    S->>A: 애니메이터에게 알림
    A->>B: 피드백 확인 후 수정
```

### 🖼️ 화면 위 스케치

```mermaid
%%{init: {'theme': 'neutral'}}%%
gantt
    title 타임라인 마커 예시
    dateFormat X
    axisFormat %s

    section 마커
    🔴 손 위치 수정     :milestone, 5, 0
    🟡 타이밍 조정      :milestone, 12, 0
    🟢 궤적 확인        :milestone, 28, 0
    🔵 표정 개선        :milestone, 35, 0

    section 재생
    재생 구간           :0, 40
```

영상의 **특정 프레임**에서 직접 그림을 그려 피드백할 수 있습니다. 감독이 원하는 수정 사항을 정확히 전달할 수 있어요.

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

### 또는 웹에서 바로 사용

**[baeframe.vercel.app](https://baeframe.vercel.app)** 에서 지금 바로 체험해보세요!

---

## 🛠️ 기술 스택

<table>
  <tr>
    <td align="center"><b>💻 Frontend</b></td>
    <td align="center"><b>⚙️ Backend</b></td>
    <td align="center"><b>☁️ Infrastructure</b></td>
  </tr>
  <tr>
    <td>
      Electron (데스크톱)<br/>
      React (웹 뷰어)<br/>
      FFmpeg (비디오 처리)
    </td>
    <td>
      Google Drive API<br/>
      Firebase Auth<br/>
      Firestore
    </td>
    <td>
      Vercel (호스팅)<br/>
      GitHub Actions (CI/CD)
    </td>
  </tr>
</table>

---

## 📚 문서 목차

| 페이지 | 설명 |
|--------|------|
| [🚀 시작하기](시작하기) | 설치 및 초기 설정 가이드 |
| [✨ 기능 상세](기능-상세) | 주요 기능 상세 설명 |
| [🌐 웹 뷰어](웹-뷰어) | 브라우저 기반 뷰어 사용법 |
| [📐 아키텍처](아키텍처) | 시스템 구조 및 기술 설계 |

---

## 🏢 만든 사람들

<table>
  <tr>
    <td align="center">
      <b>스튜디오 장빼쭈</b><br/>
      <sub>애니메이션 제작 팀</sub><br/>
      <sub>15~20명이 매일 사용하며 검증</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <b>📽️ 더 나은 애니메이션 제작을 위해, BAEFRAME과 함께하세요!</b>
</p>

<p align="center">
  <a href="https://github.com/baehandoridori/BAEFRAME">⭐ GitHub</a> · 
  <a href="https://baeframe.vercel.app">🌐 Web Viewer</a> · 
  <a href="시작하기">🚀 시작하기</a>
</p>
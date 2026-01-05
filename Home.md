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
    subgraph problem["❌ 기존 피드백 방식의 문제"]
        direction TB
        p1["💬 슬랙/메신저"]
        p1_desc["'저번에 말한 그 장면 있잖아...'<br/>맥락이 사라지고 혼란 발생"]
        
        p2["📧 이메일"]
        p2_desc["'첨부 파일 3번째 영상 02:31 부근'<br/>찾아보는 데만 10분 소요"]
        
        p3["🎬 직접 리뷰"]
        p3_desc["영상 틀고, 멈추고, 메모하고,<br/>되감고... 집중이 끊기는 반복"]
        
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

> 슬랙이나 이메일로 피드백을 주면 **"어떤 영상의 몇 초 부근"**인지 찾는 데만 시간이 걸리고,
> 직접 대면해서 설명하러 가면 **집중이 끊겨서** 실제 설명 시간보다 더 많은 리소스가 소요되었습니다.
>
> 심지어는 삐쭈님이나 혜원님 불러다가, 영상 틀어놓고 피드백 받을 땐 어땠습니까?! 
> 영상 틀고, 피드백있으면 멈추고, 슬랙이나 메모장 켜서 메모하고 다시 영상 켜고..
> 그러다가 단축키 잘못누르면 뒤로갔다가 앞으로갔다가.. **너무 혼란스럽지 않았나요?!?!**
>
> **그래서 그냥 긴빠이쳐서 내가 만들어버렸습니다.**

---

## 💡 영감을 준 서비스들

<p align="center">
<table align="center">
<tr>
<td align="center" width="33%">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Monday_logo.svg/1200px-Monday_logo.svg.png" alt="Monday.com" width="100"/><br/><br/>
<b>📋 Monday.com</b><br/>
<sub>직관적인 댓글 시스템과<br/>협업 뷰어 인터페이스</sub>
</td>
<td align="center" width="33%">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c2/Frame.io_Logo.svg/1200px-Frame.io_Logo.svg.png" alt="Frame.io" width="100"/><br/><br/>
<b>🎬 Frame.io</b><br/>
<sub>타임라인 기반 피드백과<br/>Slack 연동 워크플로우</sub>
</td>
<td align="center" width="33%">
<img src="https://syncsketch.com/wp-content/uploads/2021/03/SyncSketch-Logo-Horizontal.svg" alt="SyncSketch" width="100"/><br/><br/>
<b>✏️ SyncSketch</b><br/>
<sub>애니메이션 스튜디오 최적화<br/>실시간 드로잉 피드백</sub>
</td>
</tr>
</table>
</p>

<p align="center">
<i>이 서비스들의 놓치기 아쉬운 부분들을 결합하여 구현했습니다.</i><br/><br/>
<i>구글 드라이브를 우리 서버로 써서</i> <b>✨ 무료 ✨</b> <i>서버리스로!!</i>
</p>

---

## 🌟 왜 BAEFRAME인가?

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FF6B6B', 'primaryTextColor': '#1a1a2e', 'primaryBorderColor': '#ee5a5a', 'lineColor': '#4ECDC4', 'secondaryColor': '#45B7D1', 'tertiaryColor': '#96CEB4', 'background': '#0d1117', 'mainBkg': '#0d1117', 'nodeBorder': '#4ECDC4', 'clusterBkg': '#161b22'}}}%%
mindmap
  root((🎬 BAEFRAME))
    ))💰 비용 절감((
      자체 개발
      서버리스 아키텍처
      Google Drive 활용
    ))⚡ 빠른 성능((
      mp4 스트리밍 최적화
      빠른 로딩
      끊김 없는 재생
    ))🎯 정확한 피드백((
      타임라인 마커
      화면 위 스케치
      프레임 단위 피드백
    ))🔗 쉬운 접근((
      브라우저 기반
      설치 불필요
      링크만으로 공유
    ))🔒 안전한 보안((
      Google OAuth
      팀 단위 권한 관리
      비공개 영상 보호
```

---

## 🎥 실제 사용 흐름

### 📤 Case 1: 비동기 피드백 (링크 공유)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#4ECDC4', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#3dbdb5', 'lineColor': '#FF6B6B', 'secondaryColor': '#45B7D1', 'tertiaryColor': '#96CEB4', 'actorTextColor': '#ffffff', 'actorBkg': '#2d333b', 'actorBorder': '#4ECDC4', 'signalColor': '#e6edf3', 'signalTextColor': '#e6edf3', 'noteBkgColor': '#3fb950', 'noteTextColor': '#1a1a2e', 'noteBorderColor': '#3fb950'}}}%%
sequenceDiagram
    participant R as 🎨 리뷰어
    participant B as 📁 BAEFRAME
    participant A as 🖌️ 작업자

    R->>B: 영상 열고 피드백 작성
    Note over R,B: 코멘트 + 그리기 📝🎨
    R->>B: 링크 복사 → Slack 공유
    B-->>A: 링크 클릭으로 바로 확인
    A->>B: 피드백 보며 수정 작업
    A->>B: 새 버전 업로드
    Note over B: 버전 관리로 자동 연결 🔄
    B-->>R: 새 버전 확인 & 추가 피드백
```

> **원격 협업에 최적화!** 시간/장소 상관없이 정확한 피드백 전달

---

### 🪑 Case 2: 자리에서 실시간 피드백

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#FF6B6B', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#ee5a5a', 'lineColor': '#4ECDC4', 'secondaryColor': '#45B7D1', 'tertiaryColor': '#96CEB4', 'actorTextColor': '#ffffff', 'actorBkg': '#2d333b', 'actorBorder': '#FF6B6B', 'signalColor': '#e6edf3', 'signalTextColor': '#e6edf3', 'noteBkgColor': '#f0883e', 'noteTextColor': '#1a1a2e', 'noteBorderColor': '#f0883e'}}}%%
sequenceDiagram
    participant R as 🎨 리뷰어
    participant B as 📁 BAEFRAME
    participant A as 🖌️ 작업자

    R->>A: 자리로 가서 피드백 시작
    R->>B: BAEFRAME으로 영상 열기
    
    loop 피드백 세션
        R->>B: 말하면서 바로 마커 + 그리기
        Note over R,B: 즉각적으로 영상에 기록 ⚡
    end
    
    R-->>A: 피드백 완료!
    A->>B: 기록된 피드백 보며 수정
```

> **자리 피드백의 혼란 해결!** 말하는 동시에 기록, 나중에 다시 볼 필요 없음

---

### 🖼️ 화면 위 스케치

<table>
<tr>
<td>

**타임라인 마커 예시**

| 시간 | 마커 | 피드백 내용 |
|:---:|:---:|:---|
| `00:05` | 🔴 | 손 위치 수정 |
| `00:12` | 🟡 | 타이밍 조정 |
| `00:28` | 🟢 | 궤적 확인 |
| `00:35` | 🔵 | 표정 개선 |

</td>
<td>

```
┌─────────────────────────────────────┐
│  ▶ advancement █████████████░░░░   │
│    00:00 ──────────────────► 00:40 │
│           🔴   🟡      🟢   🔵     │
└─────────────────────────────────────┘
```

</td>
</tr>
</table>

영상의 **특정 프레임**에서 직접 그림을 그려 피드백할 수 있습니다. 원하는 수정 사항을 정확히 전달할 수 있어요.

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

<br/>

<p align="right">
<sub>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━</sub>
</p>

<h2 align="right">🎬 Credits</h2>

<p align="right">
<b>✦ CREATED BY ✦</b>
</p>

<p align="right">
<b><i>스튜디오 장삐쭈</i></b><br/>
<b>배한솔</b>
</p>

<br/>

<p align="right">
<sub>· · · · · · · · · · · · · · · · · · · ·</sub>
</p>

<p align="right">
<b>✦ SPECIAL THANKS ✦</b>
</p>

<p align="right">
<b>리드 애니메이터</b><br/>
<i>윤성원</i>
</p>

<br/>

<p align="right">
<sub>· · · · · · · · · · · · · · · · · · · ·</sub>
</p>

<p align="right">
<b>✦ TESTERS ✦</b>
</p>

<p align="right">
<b>PD</b> <i>허혜원</i><br/>
<b>Animators</b> <i>강선영 · 박정인 · 이혜민</i>
</p>

<p align="right">
<sub>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━</sub>
</p>

<br/>

---

<p align="center">
<b>📽️ 더 나은 애니메이션 제작을 위해, BAEFRAME과 함께하세요!</b>
</p>

<p align="center">
<a href="https://github.com/baehandoridori/BAEFRAME">⭐ GitHub</a> ·
<a href="https://baeframe.vercel.app">🌐 Web Viewer</a> ·
<a href="시작하기">🚀 시작하기</a>
</p>
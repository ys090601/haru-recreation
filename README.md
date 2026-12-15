<div align="center">

# HARU RECREATION

**사진모임 하루, 이야기 · Event Game & Presentation System**

행사 진행, 게임 점수, 순위 및 대형 화면 송출을 하나의 웹 인터페이스로 지원하는 레크리에이션 도구.

**HTML5 · JavaScript · Browser Storage · GitHub Pages**

[프로젝트 개요](#프로젝트-개요) · [주요 기능](#주요-기능) · [버전 현황](#버전-현황) · [실행 안내](#실행-안내)

</div>

---

## 프로젝트 개요

2026년 송년회용 PoC에서 출발한 개인 개발 프로젝트입니다. 진행자와 참가자 화면을 분리하고 행사 자료, 점수 및 순위 공개를 관리하여 현장 진행을 지원합니다. 향후 다양한 정기모임에 재사용할 수 있는 레크리에이션 시스템으로 발전시키는 것이 목표입니다.

## 주요 기능

| 기능 | 설명 |
|---|---|
| Presenter console | 게임 진행, 자료 선택 및 점수 조작 |
| Audience display | 별도 창을 활용한 TV·대형 화면 송출 |
| Presentation assets | 사전 준비한 PNG/JPG 자료 표시 |
| Scoreboard | 참가자별 점수 및 공동 순위 |
| Results export | CSV 점수 결과 저장 |

행사 승인 v0.3 후보에는 명시적 송출, 문제·정답 연결, 순차 TOP 3 공개 및 저장 안정화가 추가되었습니다. 아래 버전 구분을 확인하세요.

## System concept

```text
Presenter browser window
    ├── Slide / question control
    ├── Participant scoring
    └── Ranking & reveal
             │
             └── Audience browser window → TV / display
```

브라우저 기반 저장소를 사용하는 구조이며, 같은 브라우저 프로필 및 origin의 창을 사용합니다. 여러 기기 간 실시간 동기화나 클라우드 백업을 보장하지 않습니다.

## 버전 현황

| Branch / version | Status |
|---|---|
| main | 초기 송년회 PoC |
| [v0.3 Event Final](https://github.com/ys090601/haru-recreation/tree/31ced977b59d1c68c3ee7e9b1ce7cbb5baee2fc3) | 2026년 행사 사용 승인 기준; 이후 성공 종료 |
| General recreation platform | 범용화 기획 단계 |

v0.3은 행사 승인 기준 커밋이며 main 또는 GitHub Pages에 배포되었다는 의미는 아닙니다.

## 실행 안내

테스트 환경에서 현재 선택한 브랜치의 전체 소스를 내려받은 후:

```bash
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000/`을 열어 가상 자료로 확인합니다. 브랜치별 사용법과 제약은 [USAGE.md](USAGE.md) 및 [v0.3 사용 안내](https://github.com/ys090601/haru-recreation/blob/31ced977b59d1c68c3ee7e9b1ce7cbb5baee2fc3/USAGE.md)를 참조하세요. 실사용 중 버전·주소·브라우저 프로필 변경은 저장 데이터에 영향을 줄 수 있습니다.

## Roadmap

- [ ] 행사별 설정과 재사용 가능한 게임 구성
- [ ] 진행자·참가자 UI 개선
- [ ] 저장 및 복구 기능 고도화
- [ ] 다양한 화면 환경에서의 검증

위 항목은 후속 기획 후보이며 개발 또는 배포 완료 상태가 아닙니다.

> 실제 참가자 이름, 점수, 행사 사진 및 자료는 공개 저장소에 커밋하지 않습니다.

---

Developed by [ZEET0](https://github.com/ys090601/ZEET0)

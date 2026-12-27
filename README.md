# 서울 유닉스 보물찾기 (Seoul Unix Treasure Hunt)

> [https://joonan30.github.io/treasurehunt-web/](https://joonan30.github.io/treasurehunt-web/)

서울 명소 33곳과 15,874개 디렉터리를 배경으로 브라우저에서 바로 유닉스 명령어를 익히는 인터랙티브 보물찾기 게임입니다.

별도 프로그램을 설치하지 않고 웹 브라우저만 열면 바로 시작할 수 있습니다.

## 소개

도시 지도 제작자 태연이 서울 전역 33개 명소와 15,874개 가상 디렉터리 속에 13개의 현장 메모와 황금 서울 지도함을 숨겨 두었습니다. 종로 지도방의 첫 편지에서 출발해 남산서울타워, 광화문, 인사동, 한강공원, 반포대교, 북촌 한옥마을, 서울숲, 청계천, 롯데월드타워, 홍대, 북한산, 성수동을 거쳐 최종 목적지인 광장시장의 보물함을 여는 14단계 모험으로 구성되어 있습니다.

This browser-based interactive Unix tutorial places learners inside a 15,874-directory virtual filesystem modeled after 33 Seoul landmarks. Follow urban cartographer Taeyeon's 13 field notes from Jongno through Namsan Seoul Tower, Gwanghwamun, Insadong, Hangang Park, Banpo Bridge, Bukchon Hanok Village, Seoul Forest, Cheonggyecheon, Lotte World Tower, Hongdae, Bukhansan, and Seongsu to decode the cipher and unlock the Golden Map Box at Gwangjang Market.

## 플레이 방법

1. [서울 유닉스 보물찾기 열기](https://joonan30.github.io/treasurehunt-web/)
2. `cat Clue01_G.txt` 를 입력해 종로 지도방에 남은 첫 편지 읽기
3. 서울 명소 13곳을 돌며 유닉스 명령어로 단서를 모으고 13글자 암호 해독하기
4. 최종 목적지에서 `grep`으로 해치(`haechi`) 열쇠 번호를 찾아 `key.txt`에 저장하고 `python openLock.py`로 황금 지도함 열기

## 익히는 명령어

| Command | Description |
|---------|-------------|
| `cd` | 디렉터리 이동 (상대 경로, 절대 경로, `~`, `-`) |
| `ls` | 파일 목록과 메타데이터, 바이트 크기 정렬 (`ls -la`, `ls -lS`) |
| `cat` | 파일 내용 출력 |
| `mkdir` | 디렉터리 생성 |
| `cp` | 파일 복사 |
| `mv` | 파일 이동과 이름 변경 |
| `rm` | 영구 삭제 (휴지통 없음) |
| `gunzip` | `.gz` 압축 해제 |
| `python` / `python3` | Python 스크립트 실행과 `>` 출력 리다이렉션 |
| `tail` / `head` | 파일 끝부분, 앞부분 확인 |
| `grep` | 대용량 파일에서 문자열 검색 (`-i`, `-n` 지원) |
| `nano` / `less` | 내장 텍스트 편집기와 페이저 |
| `look` | 현재 서울 명소 풍경과 숨은 색상 ASCII 이스터에그 보기 |
| `Tab` | 긴 서울 산책로 경로 자동완성 |

## 숨은 서울 야경 이스터에그

특정 서울 명소 디렉터리로 이동(`cd`)하거나 그 안에서 `look` 명령어를 입력하면 터미널 안에서 ANSI 스타일 색상 ASCII 애니메이션이 재생됩니다.

- 여의도(`yeouido`): 한강과 63빌딩 위로 오색 불꽃이 차례로 터지는 서울세계불꽃축제 애니메이션
- 잠실과 롯데월드타워(`jamsil`, `lotteTower`): 123층 롯데월드타워 첨탑 불빛과 매직아일랜드 성, 석촌호수 반영 애니메이션
- 낙산공원(`naksanPark`): 달빛 아래 한양도성 성곽길에서 보랏빛 긴 땋은 머리의 루미 실루엣과 푸른 그림자, 호랑이와 갓 쓴 까치가 마주 선 야경 오마주 애니메이션

## 주요 기능

- 가상 파일시스템: 서울 명소 33곳, 15,874개 디렉터리가 외부 서버 없이 브라우저 메모리에서 즉시 동작
- Tab 자동완성 및 명령어 이력: 최장 공통 접두사(LCP) 기반 자동완성과 화살표 키(`↑`/`↓`) 이력 탐색
- 길잡이 고양이 나비(Nabi): 오른쪽 패널에서 현재 단계에 맞는 힌트, 13글자 암호 진행 상황, 숨은 서울 야경 이스터에그(3종) 발견 현황을 실시간 표시
- 한국어 / English 실시간 전환: UI, 안내 문구, `man` 페이지, 모든 단서 본문을 두 언어로 즉시 전환 (`?lang=en` 지원)
- 내장 `nano` 편집기, `less` 페이저, `wc`, `help`, `man`, `reset` 지원

## Credits

- Original Unix Treasure Hunt concept: Stephan J. Sanders (University of Oxford; created at MBL, Woods Hole, MA)
- Seoul Edition story and Web Terminal: Joon An

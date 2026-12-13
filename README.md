# Issue Orbit 원격 데이터 저장소 (`issueorbit-data`)

이 폴더의 JSON 파일 3개를 본인 GitHub 공개 저장소(Public Repo) 최상단에 올린 뒤, 각 파일의 **Raw URL**을 워드프레스 관리자 설정에 입력하면 자동 동기화가 작동합니다.

## 파일별 워드프레스 연결 위치
1. `airlines.json` → 워드프레스 관리자 **설정 → IO 수하물 체커** → 원격 JSON URL 입력 → 주기 `매주 1회` 저장
2. `lounges.json` → 워드프레스 관리자 **설정 → IO 라운지 매칭기** → 원격 lounges.json URL 입력 → 주기 `매주 1회` 저장
3. `seats.json` → 워드프레스 관리자 **설정 → IO 좌석 검색기** → 원격 seats.json URL 입력 → 주기 `매주 1회` 저장

## Raw URL 형식 예시
- `https://raw.githubusercontent.com/<본인깃헙아이디>/<저장소이름>/main/airlines.json`
- `https://raw.githubusercontent.com/<본인깃헙아이디>/<저장소이름>/main/lounges.json`
- `https://raw.githubusercontent.com/<본인깃헙아이디>/<저장소이름>/main/seats.json`

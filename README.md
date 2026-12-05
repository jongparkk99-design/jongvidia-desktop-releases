# JONGVIDIA Desktop — 배포 파일

1인 영상 제작자를 위한 macOS (Apple Silicon) 데스크톱 앱 JONGVIDIA 의 설치 파일만 올리는 저장소입니다. 소스 코드는 비공개입니다.

- **업데이트 (v0.4 이상):** 앱의 설정 › 앱 업데이트 › 업데이트 확인. 앱이 이 저장소의 `latest.json` 을 읽고, `releases/` 의 조각들을 받아 이어 붙인 뒤 SHA-256 으로 확인하고 교체합니다.
- 파일 크기 제한(100MB) 때문에 zip 은 `…zip.part1`, `…zip.part2` 처럼 나뉘어 있습니다. 직접 받을 땐 모두 받아서 `cat *.part* > JONGVIDIA.zip` 으로 합치세요.
- `latest.json` 에 전체 zip 의 SHA-256 이 있습니다.

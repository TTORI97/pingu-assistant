핑구 V1.0 — 별비서 V3.6 기반 독립형 PWA

배포: 새 GitHub 저장소 pingu-assistant에 압축 내부의 파일과 폴더를 그대로 업로드합니다. index.html은 저장소 최상단에 두세요. .github/workflows/market.yml은 숨김 폴더이므로 누락되지 않게 확인하세요. Settings > Pages > Deploy from a branch > main > /(root) > Save. Actions에서 Market data 실행 후 market.json 갱신을 확인하세요. GitHub 계정이 ttori97이면 예상 URL은 https://ttori97.github.io/pingu-assistant/ 입니다.
아이폰: Safari에서 배포 주소 접속 > 공유 > 홈 화면에 추가.

독립화: IndexedDB pingu-v1, localStorage pingu-retry/pingu-theme-v1/pingu-market-public, 별도 서비스워커 캐시와 manifest ID. 기존 별비서 DB를 자동으로 가져오지 않습니다. 시장 데이터는 현재 저장소의 market.json에서 읽고 기존 시장 수집 스크립트로 갱신합니다. 실시간 거래소 피드가 아닌 주기적으로 수집된 시세입니다.
기존 V3.6 기능과 암호화 방식 유지. 일반/다크/자동 테마와 시간별 캐릭터 적용. 캐릭터 이미지는 디자인 시안에서 추출한 정지 이미지입니다.
검증: JS 문법 및 JSON 파싱, 로컬 파일 참조 확인. iOS 실기기, 실제 GitHub Actions, 보안 감사 미검증. 앱 종료 판정은 기존 V3.6의 브라우저 동작에 따릅니다. 브라우저 저장소는 삭제될 수 있으므로 암호화 백업을 별도 보관하세요. 비밀번호 분실 복구 불가. 공개 저장소에 업무 자료, 개인정보, 비밀번호, 백업을 업로드하지 마세요. 캐릭터 권리 확인 없이 공개 배포하지 마세요.

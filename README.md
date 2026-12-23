# Modbus Check 0.2.0

[Windows x64 설치 파일 다운로드](https://github.com/oryx-system/ModbusCheck-Releases/releases/download/v0.2.0/ModbusCheck-0.2.0-Setup-win-x64.exe) · [버전·변경 내역](https://github.com/oryx-system/ModbusCheck-Releases/releases/tag/v0.2.0) · [SHA256](https://github.com/oryx-system/ModbusCheck-Releases/releases/download/v0.2.0/SHA256SUMS.txt)

**Excel 주소맵을 실제 통신 확인으로 이어가는 Windows용 Modbus 점검 도구입니다.** BMS·MES와 장비 연동 시 여러 워드의 숫자·문자열·비트 상태를 한 화면에서 살펴보고 기록할 수 있습니다.

- Modbus TCP/IP 및 Serial RTU/ASCII 연결 프로필
- 주소별 숫자·Float·HEX·Binary·ASCII 혼합 표시와 블록 배치
- ASCII 전체 문자열의 연속 워드 쓰기, 바이트·워드 순서와 패딩·전송 값 미리보기
- 16비트 상태와 비트별 설명, 명시적 검토·확인을 거치는 값 편집
- 여러 신호의 트렌드, 점 크기 설정·숨김과 읽기 기록 표·CSV/XLSX 내보내기
- XLSM 주소맵 가져오기·내보내기와 PDU0~1000, 1001주소 표준 양식
- Holding Register FC03 / Input Register FC04, 0·1 기반 참조 표시 선택

Windows x64와 Chrome 또는 Edge가 필요합니다. Node.js 24.24.0과 필요한 라이브러리는 설치 파일에 포함돼 별도 Node 설치가 필요 없습니다. 앱은 연결되지 않은 상태로 시작합니다. 표시는 실제 통신 범위와 0·1 기반 주소를 확인해 사용하세요. Input Register는 읽기 영역이며 앱에서 장치 쓰기를 제공하지 않습니다.

## 0.2.0 변경사항

- **통신 설정 자동 검색:** TCP와 시리얼에서 정한 범위 안을 읽기 전용으로 검색해 응답하는 설정을 찾습니다.
- **Excel 주소맵:** 편집용 XLSM 양식으로 내보내고, 결과가 빈칸인 수식이 들어 있는 주소맵도 가져옵니다. 예전 버전에서 만든 XLSX 주소맵도 계속 읽습니다.
- **값 되읽기:** 엑셀로 내보낸 값이 주소 형식(정수·실수·문자열·비트)대로 다시 들어오도록 고쳤습니다.
- **표에서 바로 편집:** 값을 눌러 고치고 검토 창에서 확인한 뒤에만 장치에 씁니다. 한 칸에는 값 하나만 받아 옆 주소를 건드리지 않습니다.
- **차트:** 그래프를 먼저 보여 주고, 점 크기 조절과 CSV·Excel 저장을 제공합니다.
- **연속 읽기:** 값 편집을 취소하거나 바꾸지 않았을 때 읽기가 멈춰 있던 문제를 고쳤습니다.
- **표시 설정 파일:** 기본 설정만 쓰는 장치에서 저장한 파일이 열리지 않던 문제를 고쳤습니다.
- 공식 Node.js 24.24.0 보안 수정판을 포함합니다.

## 시작하기

1. 설치 후 바탕화면 또는 시작 메뉴에서 Modbus Check를 실행합니다.
2. 장비에 맞는 TCP/IP 또는 Serial 연결 조건, 기능코드와 주소 범위를 설정합니다.
3. 현재 받은 값은 중앙 표에서 확인하고 표시 형식·이름을 설정합니다. 표시·이름 변경은 장치에 쓰지 않습니다.
4. 값 변경은 편집창의 현재값·초안·전송 값과 명시적 확인 단계를 거칩니다. 실제 현장 장비의 권한·절차는 사용자가 확인해야 합니다.
5. 주소맵은 Excel로 작성한 뒤 가져오기 미리보기·확인을 거칩니다. 문서 값은 실제 받은 값이나 쓰기 기준값으로 취급하지 않습니다.
6. 표준 양식은 내장 기본 양식이고, 현재 주소맵 내보내기는 현재 정의를 담습니다. 자동 행·비트 확장에는 VBA가 필요합니다.

업데이트 전 사용 중인 장치 연결·기록을 안전하게 마무리하세요. 설치 프로그램은 실행 중 앱을 임의 종료하지 않습니다. 마지막 앱 창을 닫으면 해당 앱이 소유한 서버와 기록을 정리합니다. 기존 설정·기록은 업데이트·제거 시 보존됩니다.

## 사용 전 확인

- 설치할 때 Windows가 게시자를 확인하라는 창을 띄울 수 있습니다. 공식 릴리스의 파일인지 SHA256으로 확인하고 설치하세요.
- 매크로 알림과 회사 보안 정책은 그대로 적용됩니다. 앱은 보안 설정을 바꾸지 않습니다. 매크로를 쓸 수 없는 PC에서는 전산 담당자에게 문의하세요.
- 장비마다 주소 기준(0/1)과 바이트·워드 순서가 다릅니다. 장비 설명서와 맞춰 보고, 값을 쓰기 전에는 의미를 아는 주소부터 읽어 확인하세요.

매크로 보안 안내는 설치 폴더의 docs/excel-macro-security.ko.md, 설치 파일·해시는 [공식 릴리스](https://github.com/oryx-system/ModbusCheck-Releases/releases/tag/v0.2.0)를 참고하세요.

## 이용 조건과 고지

개인·업무에서 무료로 사용할 수 있습니다. 앱 자체 소스 저장소는 비공개입니다. 재배포·수정·재판매·OEM은 별도 허가가 필요합니다. 타사 구성요소의 원래 라이선스가 부여하는 권리는 유지됩니다. [앱 이용 조건](https://github.com/oryx-system/ModbusCheck-Releases/blob/main/APPLICATION-USAGE-TERMS.ko.md)과 [타사 구성요소 고지](https://github.com/oryx-system/ModbusCheck-Releases/blob/main/THIRD-PARTY-NOTICES.ko.md), 설치본의 원본 LICENSE/NOTICE를 확인하세요.

공식 안내: https://oryxdatasafe.co.kr/#free-tools/modbus-check

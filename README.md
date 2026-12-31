# UART IP: RTL to GDS (Cadence 45 nm Digital Flow)

사양서(UART IP Spec Rev 1.0)를 기준으로 UART IP를 설계하고, RTL부터 블록 단위 PnR, Sign-off까지 전 과정을 수행한 Cadence Academy Certificate 프로젝트입니다.

| 항목 | 결과 |
|---|---|
| 기능 검증 | Self-checking TB, Function / Pre-layout / Post-layout max·min 시뮬레이션 4회 모두 TEST PASSED |
| 합성 (Genus, 16 ns) | Setup WNS +14.997 ns, 셀 563개, 면적 2,984.7 µm² |
| PnR (Innovus) | DRC 0 / Connectivity 0, Die 77.8 × 76.57 µm, Hold 버퍼 169개 삽입 |
| Sign-off STA (Tempus) | Setup WNS +12.938 ns (SS), Hold WNS +0.059 ns (FF), 위반 0 → ECO 불필요 |
| 등가성 검사 (Conformal) | Pre-layout / Post-layout EC 모두 PASS (223 compare points) |

## 설계 사양

- 프레임: Start 1 + Data 8 (LSB first) + Stop 1, No parity
- Baud rate 115,200 bps (DIVISOR 27), 16x oversampling, mid-bit 샘플링
- TX / RX FIFO 각 8-depth × 8-bit, 인터럽트 4종 (TX empty, RX full, frame error, overrun)
- 모듈 6개: `_UART_TOP`, `_BAUD_GEN_16X`, `_SYNC_FIFO_8x8`, `_UART_TX`, `_UART_RX`, `_UART_REG_IF`

## 디렉터리 구성

```
proj1_make/TOP/
├── RTL/     UART RTL (6 modules)
├── SIM/     FUNCTION · PRE · POST(max/min) 시뮬레이션 스크립트, TESTBENCH
├── SYN/     Genus 합성 스크립트, 제약(cons), 리포트
├── STA/     Pre-layout STA (Tempus)
├── EC/      Conformal LEC dofile (Pre / POST)
├── PNR/     Innovus 0_InitDesign ~ 6_ECO, Tempus sign-off, 레이아웃 캡처 스크립트
└── DOC/     블록 다이어그램, PnR Import 파일 정리, 포트폴리오 (PDF / PPTX, KO·EN)
```

포트폴리오: `proj1_make/TOP/DOC/UART_IP_Portfolio_KO.pdf` (영문 `_EN`, Front-End만 `_FE_`, Back-End만 `_BE_`)

## 주요 문제 해결

| 단계 | 문제 | 해결 |
|---|---|---|
| Pre-layout Sim | Genus SDF는 max 값만 기록 → 기본(TYPICAL) 적용 시 지연 0 | SDF를 `MAXIMUM`으로 지정해 실제 셀 지연 반영 |
| Placement | 리셋 핀 3개가 상수로 Tie 셀 없이 연결 | `addTieHiLo`로 TIEHI 2개 삽입 |
| CTS 후 | 입력 → TX FIFO Hold -1 ps (8 경로), 클록 트리 지연 약 0.4 ns 때문 | `holdTargetSlack 0.02`로 Route 후 RC 변화까지 여유 확보 |
| Route 후 | `i_addr → o_rdata` Hold -8 ps | `optDesign -postRoute -hold` 2회 → +0.022 ns |
| Post-layout Sim | 시뮬레이션 계층과 Tempus SDF 계층 불일치 | 계층 넷리스트(`saveNetlist` hier) 추가 출력 |

## 작업 방식과 AI 활용

- **직접 수행:** 학교 서버에서 Xcelium, Genus, Conformal, Tempus, Innovus 전 단계를 직접 실행하고, 로그와 리포트, 파형, 레이아웃을 확인하며 다음 단계를 판단했습니다. 타이밍 위반의 원인 분석과 수정 방향(Tie 셀, Hold 마진, 2회 Hold 최적화) 결정, 결과 검증도 직접 했습니다.
- **AI 보조 (Claude Code):** 사양서 기반 RTL·테스트벤치 초안 작성, 수업 tcl 양식에 맞춘 스크립트 정리, 에러 로그 해석, 포트폴리오와 문서 작성에 활용했습니다. AI가 만든 코드는 모두 시뮬레이션, 합성, EC, STA로 검증한 뒤 사용했습니다.
- 커밋 작성자가 `Claude`로 표시된 커밋은 AI 세션에서 정리해 올린 기록입니다.

## 보안

GPDK045 라이브러리 파일과 PDK 데이터가 포함된 결과물(넷리스트, SDF, GDS, `.dat`)은 저장소에 포함하지 않았습니다. 문서에는 라이브러리 이름과 PVT 조건만 기재했습니다.

## 개선 과제

- 지연 셀 허용 시 Hold 버퍼 수 감축
- I/O 지연 예산을 SoC 실제 값으로 재설정
- Voltus IR-drop 분석

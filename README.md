# EZClone (by EZMode Labs)

![EZClone 메인 화면](./assets/ezclone-main.jpg)

> **Windows 10/11용 약 3MB 초경량 무설치 디스크 복제·마이그레이션·스마트 이미지 백업/복원 도구**  
> 순수 Rust + Win32 API 기반으로 개발되어 외부 런타임 없이 단일 실행 파일로 빠르게 동작합니다.

- **저장소 안내**: 이 저장소는 **EZClone 공식 실행 파일 배포 전용 Public 저장소**입니다. (소스 코드는 비공개로 유지됩니다.)
- **공식 블로그**: [EZMode Labs 공식 블로그 (easymodelab.blogspot.com)](https://easymodelab.blogspot.com/) · [About](https://easymodelab.blogspot.com/p/about.html)

---

## 공식 제작기 및 사용 가이드

- [초경량 디스크 복제 툴 EZClone 제작기: 상용 툴 대신 Rust로 직접 만든 이유](https://easymodelab.blogspot.com/2026/12/ezclone-rust-disk-cloning-tool.html)
- [EZClone 사용 가이드: 5단계 마법사 & 4단계 복제 옵션](https://easymodelab.blogspot.com/2026/12/ezclone-user-guide-5step-wizard.html)
- [EZClone 4단계 복제 옵션 완벽 정리 & 배치파일(.bat) 자동 백업·복원 활용법](https://easymodelab.blogspot.com/2026/12/ezclone-clone-options-bat-automation.html)

---

## 최신 버전 다운로드

- **최신 버전**: [`v1.0.261218.1446`](https://github.com/edjokaren-commits/EZClone-Releases/releases/tag/v1.0.261218.1446)
- **전체 릴리즈 목록**: [GitHub Releases 페이지](https://github.com/edjokaren-commits/EZClone-Releases/releases)
- **직접 다운로드**: [**EZClone_v1.0.261218.1446.zip 다운로드**](https://github.com/edjokaren-commits/EZClone-Releases/releases/download/v1.0.261218.1446/EZClone_v1.0.261218.1446.zip)

### 구성 파일

| 구분 | 파일명 | 크기 | 설명 |
| :--- | :--- | :--- | :--- |
| **GUI** | `just-clone-gui.exe` | 약 3.15 MB (`3,303,424` bytes) | 5단계 마법사 기반 그래픽 사용자 인터페이스 |
| **CLI** | `just-clone.exe` | 약 2.76 MB (`2,896,384` bytes) | 스크립트 및 자동화 배치 작업용 커맨드라인 도구 |

---

## 핵심 기능 요약

1. **초경량·무설치 단일 파일 실행**  
   별도의 .NET / VC++ 재배포 패키지나 외부 런타임이 필요 없으며, Windows PE 환경 및 저사양 산업용 PC에서도 즉시 실행됩니다.
2. **HDClone 스타일의 5단계 마법사**  
   `1. 작업 모드` → `2. 원본 선택` → `3. 대상 선택` → `4. 복제 옵션` → `5. 미리보기 및 실행`의 직관적인 단계별 UI를 제공합니다.
3. **4가지 작업 모드 지원**  
   - 내 Windows 통째로 옮기기 (시스템 마이그레이션)
   - 다른 디스크 통째로 복제 (전체 디스크 복제)
   - 디스크를 이미지 파일로 백업 (`.ictimg` / `.img`)
   - 이미지 파일을 디스크로 복원 (`.ictimg` / `.img` → 디스크)
4. **이기종 용량 디스크 간 다중 파티션 양방향 비율 자동 조절**  
   큰 디스크 ↔ 작은 디스크 간 복제·복원 시 데이터 파티션 크기를 비율에 맞춰 자동 조절하며, **EFI(300MB) / 복구 파티션(750MB) 고정 옵션**을 지원합니다.
5. **시각적 파티션 배치 미리보기 & 작업 제어**  
   실행 전 파티션 배치 미리보기 바를 제공하며, 작업 중 `[멈춤]` / `[이어서]` / `[취소]` 및 `[완료 후 종료]` 옵션을 지원합니다.
6. **자동 로그 및 누적 요약 기록**  
   실행 파일 옆 `logs\` 폴더에 작업별 상세 로그와 누적 요약이 자동으로 저장됩니다.
7. **CLI 연동 및 자동화 배치 파일 내보내기**  
   GUI에서 설정한 옵션을 그대로 실행할 수 있는 **CLI 명령어 및 `.bat` 배치 파일 저장** 기능을 지원합니다.

---

## 빠른 시작 (사용 방법)

1. 상단의 [**EZClone_v1.0.261218.1446.zip**](https://github.com/edjokaren-commits/EZClone-Releases/releases/download/v1.0.261218.1446/EZClone_v1.0.261218.1446.zip)을 다운로드하고 원하는 폴더에 압축을 해제합니다.
2. `just-clone-gui.exe`를 **관리자 권한으로 실행**합니다. (디스크/파티션 직접 접근을 위해 관리자 권한이 필요합니다.)
3. 5단계 마법사 안내에 따라 **작업 모드 → 원본 → 대상 → 복제 옵션**을 선택한 뒤, 파티션 미리보기를 확인하고 **`작업 시작`**을 누릅니다.

---

## 주의사항

- **현재 부팅 중인 OS 디스크 보호**: 실행 중인 Windows가 설치된 디스크를 대상으로 덮어쓰지 않도록 안전 차단 기능이 적용되어 있습니다.
- **사전 백업 권장**: 디스크 복제 및 이미지 복원은 대상 디스크의 기존 데이터를 덮어쓰므로, 작업 전 중요 데이터를 별도 매체에 백업하시기 바랍니다.
- **Windows SmartScreen 경고 안내**: 코드 서명 미적용 실행 파일이므로 최초 실행 시 *"Windows의 PC 보호"* 창이 나타날 수 있습니다. 이 경우 **`추가 정보` → `실행`**을 클릭하여 실행하세요.

---

## 버전 기록 (Changelog)

### [v1.0.261218.1446](https://github.com/edjokaren-commits/EZClone-Releases/releases/tag/v1.0.261218.1446) (최초 공개 릴리즈)
- Windows 10/11용 GUI(`just-clone-gui.exe`) 및 CLI(`just-clone.exe`) 최초 공개
- 4가지 작업 모드(시스템 마이그레이션, 전체 디스크 복제, 이미지 백업/복원) 및 5단계 마법사 탑재
- 이기종 디스크 다중 파티션 자동 크기 조절, 작업 일시정지/재개, `logs\` 자동 기록, `.bat` 내보내기 지원

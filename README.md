# EZClone (by EZMODE LABS)

![EZClone 메인 화면](./assets/ezclone-main.jpg)

> **Windows 10/11용 초경량 무설치 디스크 복제·마이그레이션·스마트 이미지 백업/복원 도구**  
> 순수 Rust + Win32 API 기반으로 개발되어 외부 런타임 없이 빠르게 동작합니다. (GUI + CLI 2파일 ZIP 패키지)

- **공식 홈페이지 (다운로드 페이지)**: [**https://ezmodelabs.github.io/EZClone-Releases/**](https://ezmodelabs.github.io/EZClone-Releases/) *(한국어/영어 지원, 최신 릴리즈·Changelog 자동 반영)*
- **저장소 안내**: 이 저장소는 **EZClone 공식 실행 파일 배포 전용 Public 저장소**입니다. (소스 코드는 비공개로 유지됩니다.)
- **공식 블로그**: [EZMODE LABS 공식 블로그 (easymodelab.blogspot.com)](https://easymodelab.blogspot.com/) · [About](https://easymodelab.blogspot.com/p/about.html)

---

## 공식 제작기 및 사용 가이드

- [초경량 디스크 복제 툴 EZClone 제작기: 상용 툴 대신 Rust로 직접 만든 이유](https://easymodelab.blogspot.com/2026/12/ezclone-rust-disk-cloning-tool.html)
- [EZClone 사용 가이드: 5단계 마법사 & 4단계 복제 옵션](https://easymodelab.blogspot.com/2026/12/ezclone-user-guide-5step-wizard.html)
- [EZClone 4단계 복제 옵션 완벽 정리 & 배치파일(.bat) 자동 백업·복원 활용법](https://easymodelab.blogspot.com/2026/12/ezclone-clone-options-bat-automation.html)

---

## 최신 버전 다운로드

- **공식 다운로드 페이지**: [https://ezmodelabs.github.io/EZClone-Releases/](https://ezmodelabs.github.io/EZClone-Releases/)
- **최신 버전**: [`v1.1.261223.1640`](https://github.com/ezmodelabs/EZClone-Releases/releases/tag/v1.1.261223.1640) ([Latest 바로가기](https://github.com/ezmodelabs/EZClone-Releases/releases/latest))
- **전체 릴리즈 목록**: [GitHub Releases 페이지](https://github.com/ezmodelabs/EZClone-Releases/releases)
- **직접 다운로드**: [**EZClone_v1.1.261223.1640.zip 다운로드**](https://github.com/ezmodelabs/EZClone-Releases/releases/download/v1.1.261223.1640/EZClone_v1.1.261223.1640.zip) (약 3.33 MB / `3,490,661` bytes)

### 구성 파일 (2파일 ZIP 패키지)

| 구분 | 파일명 | 크기 | 설명 |
| :--- | :--- | :--- | :--- |
| **GUI** | `EZClone.exe` | 약 3.27 MB (`3,424,768` bytes) | 5단계 마법사 기반 그래픽 사용자 인터페이스 |
| **CLI** | `ezclonecli.exe` | 약 3.25 MB (`3,406,336` bytes) | 스크립트·배치 자동화 및 복제 후 ID/EFI 관리용 커맨드라인 도구 |

---

## 핵심 기능 요약

1. **초경량·무설치 실행**  
   별도의 .NET / VC++ 재배포 패키지나 외부 런타임이 필요 없으며, Windows PE 환경 및 저사양 산업용 PC에서도 즉시 실행됩니다.
2. **HDClone 스타일의 5단계 마법사 & 다크 터미널 로그 콘솔**  
   `1. 작업 모드` → `2. 원본 선택` → `3. 대상 선택` → `4. 복제 옵션` → `5. 미리보기 및 실행`의 직관적인 UI와 Source/Target 카드, 파티션 레이아웃 바, 실시간 로그 콘솔(TXT/CSV 내보내기)을 제공합니다.
3. **4가지 작업 모드 지원**  
   - 내 Windows 통째로 옮기기 (시스템 마이그레이션)
   - 다른 디스크 통째로 복제 (전체 디스크 복제)
   - 디스크를 이미지 파일로 백업 (`.ictimg` / `.img`)
   - 이미지 파일을 디스크로 복원 (`.ictimg` / `.img` → 디스크)
4. **이기종 용량 디스크 간 다중 파티션 비율 자동 조절 (2가지 전략 선택)**  
   - **원본 파티션 순서 및 전체 비율 유지**: MSR(16MB)을 제외한 EFI·Recovery·OS·데이터 파티션을 원본 비율대로 자동 조절
   - **시스템/복구 파티션 고정 후 OS·데이터 영역만 확장**: EFI(300MB)·MSR(16MB)·Recovery(750MB) 크기를 고정하고 남는 용량을 OS·데이터 파티션에만 할당
5. **복제 후 자동 부팅 안정화 (단독 부팅 및 듀얼 디스크 충돌 방지)**  
   - `--regenerate-ids` 적용 직후 오프라인 `HKLM\SYSTEM\MountedDevices` 자동 초기화 (부팅 시 DWM 세션 로그오프 오류 방지)
   - 대상 디스크 `bcdboot` 자동 재작성(UEFI/BIOS 분기) 및 `bcdedit` 부팅·복구 플래그 정리 (`0xc0000001` 부팅 오류 방지)
   - 오프라인/읽기 전용 상태 대상 디스크 자동 온라인 정리 후 작업 수행
6. **복제 후 식별자·EFI 관리 및 롤백 CLI (`ezclonecli.exe`)**  
   - `post-clone-id`: GPT Disk/Partition GUID(백업 GPT CRC32 포함)·MBR 시그니처·NTFS 볼륨 시리얼 재생성 및 단독 마스터 BCD 보호
   - `isolate-efi`: 슬레이브/백업 디스크의 중복 EFI 파티션을 삭제 대신 Type GUID 격리(원복 가능)
   - `rollback`: 저장된 JSON 스냅샷 로그 기반 원본 GUID·EFI 속성 원복
7. **시각적 파티션 배치 미리보기, 작업 제어 & 배치 자동화**  
   실행 전 파티션 배치 미리보기 바, 작업 중 `[멈춤]` / `[이어서]` / `[취소]` / `[완료 후 즉시 종료]`, `logs\` 자동 기록, 그리고 `ezclonecli.exe` 기반 `.bat` 배치 파일 내보내기를 지원합니다.

---

## 빠른 시작 (사용 방법)

1. [공식 홈페이지](https://ezmodelabs.github.io/EZClone-Releases/) 또는 [**EZClone_v1.1.261223.1640.zip**](https://github.com/ezmodelabs/EZClone-Releases/releases/download/v1.1.261223.1640/EZClone_v1.1.261223.1640.zip)에서 압축 파일을 다운로드하고 원하는 폴더에 압축을 해제합니다.
2. `EZClone.exe`를 **관리자 권한으로 실행**합니다. (디스크/파티션 직접 접근을 위해 관리자 권한이 필요합니다.)
3. 5단계 마법사 안내에 따라 **작업 모드 → 원본 → 대상 → 복제 옵션**을 선택한 뒤, 파티션 미리보기를 확인하고 **`작업 시작`**을 누릅니다.

---

## 주의사항

- **현재 부팅 중인 OS 디스크 보호**: 실행 중인 Windows가 설치된 디스크(OS/부팅/페이지파일)를 대상으로 덮어쓰지 않도록 안전 차단 기능이 적용되어 있습니다.
- **사전 백업 권장**: 디스크 복제 및 이미지 복원은 대상 디스크의 기존 데이터를 덮어쓰므로, 작업 전 중요 데이터를 별도 매체에 백업하시기 바랍니다.
- **Windows SmartScreen 경고 안내**: 코드 서명 미적용 실행 파일이므로 최초 실행 시 *"Windows의 PC 보호"* 창이 나타날 수 있습니다. 이 경우 **`추가 정보` → `실행`**을 클릭하여 실행하세요.

---

## 라이선스 및 이용 안내

EZClone은 **EZMODE LABS**가 배포하는 **독점 프리웨어(Closed-Source Freeware)**입니다.

- **허용되는 사항**: 공식 GitHub Releases를 통한 무료 다운로드·사용, 개인 PC 및 테스트 환경 활용, 공식 다운로드 페이지/릴리즈 링크 공유
- **제한되는 사항**: 실행 파일의 무단 재배포·변조·리패키징·상업적 판매, 디컴파일/역공학, 별도 허가 없는 타 패키지 포함 배포 금지
- **면책 조항**: 본 소프트웨어는 "있는 그대로(AS IS)" 제공되며, 디스크 작업 중 발생할 수 있는 데이터 손실이나 시스템 오류에 대해 EZMODE LABS는 책임을 지지 않습니다.  
  © 2026 **EZMODE LABS**. All rights reserved.

---

## 버전 기록 (Changelog)

> 최신 버전 목록은 [공식 홈페이지(Changelog)](https://ezmodelabs.github.io/EZClone-Releases/#changelog)에서 GitHub Releases와 실시간으로 자동 동기화됩니다.

### [v1.1.261223.1640](https://github.com/ezmodelabs/EZClone-Releases/releases/tag/v1.1.261223.1640) (최신)
- `--regenerate-ids true` 직후 대상 디스크 `BCD` 자동 재작성(`bcdboot` UEFI/BIOS 분기) 및 `bcdedit` 부팅·복구 플래그 정리(`bootstatuspolicy ignoreallfailures`, `recoveryenabled No`) 추가 — 복제 후 단독 부팅 시 `0xc0000001` 오류 방지
- 4단계 파티션 자동 조절 전략 2종 명확 분리 (`원본 파티션 순서 및 전체 비율 유지` vs `시스템/복구 파티션 고정 후 OS·데이터 영역만 확장`)
- GUI(`EZClone.exe`) + CLI(`ezclonecli.exe`) 2파일 ZIP 배포 패키지 통일

### [v1.1.261223.1124](https://github.com/ezmodelabs/EZClone-Releases/releases/tag/v1.1.261223.1124)
- 시스템 마이그레이션·이미지 복원 `bcdboot` 직전 오프라인 `HKLM\SYSTEM\MountedDevices` 자동 초기화 추가 (복제 후 부팅 시 DWM 로그오프 오류 해결)
- `diskpart clean` 전 `online disk noerr` / `attributes disk clear readonly noerr` 추가 (오프라인 디스크 `0x8004280A` 오류 예방)
- 복제 후 식별자 재생성(`post-clone-id`), 슬레이브 EFI 격리(`isolate-efi`), 롤백(`rollback`) 모듈 및 `ezclonecli.exe` CLI 서브커맨드 탑재

### [v1.0.261221.1616](https://github.com/ezmodelabs/EZClone-Releases/releases/tag/v1.0.261221.1616)
- 2·3단계 Source/Target 드라이브 카드 및 네이티브 파티션 레이아웃 바, 5단계 다크 터미널 로그 콘솔(TXT/CSV 내보내기) UI 개편
- 1:1 동종 디스크 복제 옵션 및 용량 검증 보강

### [v1.0.261218.1446](https://github.com/ezmodelabs/EZClone-Releases/releases/tag/v1.0.261218.1446) (최초 공개 릴리즈)
- Windows 10/11용 GUI 및 CLI 최초 공개
- 4가지 작업 모드(시스템 마이그레이션, 전체 디스크 복제, 이미지 백업/복원) 및 5단계 마법사 탑재
- 이기종 디스크 다중 파티션 자동 크기 조절, 작업 일시정지/재개, `logs\` 자동 기록, `.bat` 내보내기 지원

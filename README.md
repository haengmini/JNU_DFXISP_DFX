# JNU_DFXISP_DFX — 2장. Scene Checker IP 설계 및 DFX 전환 구성

AMD ZCU104(`xczu7ev-ffvc1156-2-e`) 기반 **DFXISP** 튜토리얼의 2장 저장소입니다.  
PL 정적 요소(Static Logic)에 배치되는 장면 조도 판정기(`checker_scan` HLS + 히스테리시스·DFX 트리거 RTL)를 Vitis Unified IDE 2024.1과 Vivado 2024.1에서 검증·패키징(`checker_ip`)하고, Normal/Lowlight ISP 재구성 모듈(RM)과 DFX 부분 재구성(Dynamic Function eXchange) 회로를 통합·구현·검증합니다.

## 구성

```text
JNU_DFXISP_DFX/
├── docs/
│   ├── ch2_dfx.pdf                   # 2장 튜토리얼 문서 (문서형 PDF)
│   └── ch2_dfx_slides.pdf            # 2장 튜토리얼 슬라이드 (슬라이드형 PDF)
├── checker/
│   ├── checker.hpp, checker.cpp      # Scene Checker HLS C++ 소스 (checker_scan)
│   ├── checker_tutorial_tb.cpp       # HLS C-Simulation 튜토리얼 테스트벤치
│   ├── checker_hysteresis.v          # Schmitt 히스테리시스 FSM (PL 정적 요소 RTL)
│   ├── dfxc_trigger_adapter.v        # PG374 one-hot 트리거 어댑터 RTL
│   ├── pr_latency_probe.v            # DFX 전환 지연 계측 RTL
│   ├── checker_ip.v                  # checker 통합 래퍼 RTL
│   └── tb/                           # checker RTL 테스트벤치 3종
├── dfx_shell/
│   ├── icap_dfx_bridge.v             # ICAPE3 프리미티브 브리지 RTL
│   ├── dfx_safety_guard.v            # DFX 안전 가드 RTL (permit/commit/drain/fault)
│   ├── axi_response_error_observer.v # AXI 응답 오류 감시기 RTL
│   ├── axi_response_monitor_wrapper.v# BD MONITOR 래퍼 RTL
│   └── tb/                           # 가드·응답 관측기 시뮬레이션 테스트벤치 2종
├── rm_wrapper/
│   └── rm_control.v                  # RM AXI4-Lite AP_CTRL + rm_ap_idle 제어 래퍼
├── ip_repo/
│   ├── NormalISP/                    # NormalISP HLS export IP (ap_ctrl_hs 핀 노출)
│   └── LowlightISP/                  # LowlightISP HLS export IP (ap_ctrl_hs 핀 노출)
├── hls_workspace/                    # (로컬 전용, 사용자가 생성 — .gitignore 제외)
└── vivado_workspace/                 # (로컬 전용, 사용자가 생성 — .gitignore 제외)
```

> `hls_workspace/`와 `vivado_workspace/`는 로컬 전용 작업 공간으로 Git 추적에서 제외됩니다. 저장소에는 기본 소스 파일과 PDF 문서만 포함됩니다.  
> 참고: 전체 통합 BD·구현·비트스트림 배치 재현 Tcl 스크립트는 `dfxisp_v2/vivado/`에 있습니다.

## 시작하기

1. 아래 두 가지 형식 중 편한 문서를 선택해 절차를 따라 진행합니다.
   - **문서형(Word 기반) PDF:** [docs/ch2_dfx.pdf](docs/ch2_dfx.pdf)
   - **슬라이드형(PPTX 기반) PDF:** [docs/ch2_dfx_slides.pdf](docs/ch2_dfx_slides.pdf)
2. Vitis Unified IDE (HLS 컴포넌트 작업):

```bash
source /tools/Xilinx/Vitis/2024.1/settings64.sh && vitis -w ./hls_workspace
```

3. Vivado (RTL 시뮬레이션 및 `checker_ip` 패키징):

```bash
source /tools/Xilinx/Vivado/2024.1/settings64.sh && vivado
```

- **대상 파트:** `xczu7ev-ffvc1156-2-e` (ZCU104)
- **목표 클럭:** `4ns` (250 MHz, HLS)
- **보드 필요 여부:** 불필요 (Ubuntu PC + Vitis/Vivado 2024.1로 완료)

## 전체 튜토리얼 저장소

| 구분 | 내용 | 저장소 |
|---|---|---|
| 전체 안내 | 튜토리얼 목차 및 테스트 데이터셋(`Dataset/`) | [JNU_DFXISP_Tutorials](https://github.com/haengmini/JNU_DFXISP_Tutorials) |
| 1장 | Vitis HLS로 Normal ISP 생성 | [JNU_DFXISP_ISP](https://github.com/haengmini/JNU_DFXISP_ISP) |
| 2장 | DFX 전환 제어 회로와 부분 재구성 통합 (현재 저장소) | [JNU_DFXISP_DFX](https://github.com/haengmini/JNU_DFXISP_DFX) |
| 3 · 4장 | Vitis AI 양자화·컴파일, Vivado DPU 통합 및 XSA 생성 | [JNU_DFXISP_AI](https://github.com/haengmini/JNU_DFXISP_AI) |
| 5장 | 통합 XSA로 PetaLinux 이미지 빌드·패키징 | [JNU_DFXISP_Petalinux](https://github.com/haengmini/JNU_DFXISP_Petalinux) |

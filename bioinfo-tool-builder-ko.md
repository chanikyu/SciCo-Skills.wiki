# 🛠️ bioinfo-tool-builder

[English](bioinfo-tool-builder) · 🌐 **한국어** · [日本語](bioinfo-tool-builder-ja) · [中文](bioinfo-tool-builder-zh) · [Español](bioinfo-tool-builder-es)

**연구 목표를 검증된, 진입 장벽 낮은 생물정보학 도구로** 전환합니다 — 대부분 자율적으로.
연구 → 갭 분석 → 알고리즘 설계 → 타당성 증명 → 규모 확장 → **정직한
벤치마크**를 진행하며, 논문과 기존 도구에 대한 **심층 병렬 서브에이전트** 분석, **conda로 격리된**
개발, 그리고 **두 관점 리뷰**(코드 + 파이프라인 흐름)를 사용합니다. **4개의 중요한 게이트에서만** 사용자를 중단시킵니다.

## 🤖 Claude에서 사용하기

> *"<목표>를 하는, 기존 도구보다 더 정확한 생물정보학 도구를 만들어줘."*

Claude는 전체 파이프라인을 실행하고 4개 게이트에서 보고하며 — 기존 도구가
이미 우세하면 **재사용**을 권하고, 경쟁 도구를 진정으로 이기는 것이 없으면 **STOP**을 권합니다.

## 작동 방식

- **심층 조사**(병렬 서브에이전트): 논문 + 기존 도구 → SOTA 기준선 + 갭.
- **게이트**: G1 평가 가능한가? · G2 **재사용 / 래핑 / 구축** · G3 **실제 경쟁 도구 대비 Go/No-Go** · G4 정직한 보고.
- **승리 조건** — 실제 경쟁 도구보다 **정답(ground truth)에 더 가까움**(정확도 우선;
  속도/메모리는 부차; **한 줄 명령 CLI + 낮은 진입 장벽 필수**).
- **정직성** — 아무것도 이기지 못하면 → **STOP**; 사소한 기준선에 대한 승리를 경쟁 도구에 대한 승리로 절대 팔지 않습니다.

## 예시 출력

한 데모 실행은 ANI 추정기 **`kani`**를 만들어, 정확한 정답이 있는 시뮬레이션 벤치마크에서 실제
경쟁 도구 **`sourmash`와 정면 대결**로 벤치마크했습니다. kani(적응형 *k*)는 낮은 발산도에서는 sourmash와 대등하고,
고정 *k* MinHash가 무너지는 **높은 발산도에서 참 ANI에 훨씬 더 가깝습니다**.

<p align="center">
<img src="https://raw.githubusercontent.com/chanikyu/SciCo-Skills/main/assets/bioinfo-tool-builder-example.png" width="82%" alt="kani vs sourmash: ANI estimation error vs sequence divergence"/>
</p>

<p align="center"><sub>Example output from a demo run (simulated benchmark, exact truth). Lower = closer to the true ANI.</sub></p>

## 위험 완화책 (내장)

- **벤치마크 정답 계층** — 확립된 벤치마크 → 정확한 정답 시뮬레이션 → 직교(orthogonal) 프록시 → 불변식.
- **두 규모 연산** — POC/테스트용 소형 CPU 계층, Go 이후에만 전체 규모(자원 추정 먼저).
- **검증 없이 주장 금지** — 수치는 오직 테스트된 하네스에서만 보고되며, 모든 "우리가 SOTA를 이겼다"는 주장은
  독립 서브에이전트가 **적대적으로 검증**합니다.

## 환경

관심사별로 conda 격리(도구용 개발 환경, 경쟁 도구용 별도 고정 환경); 스펙은
빌드를 재현할 수 있도록 매니페스트에 보존됩니다. [Installation](Installation-ko)을 참고하세요.

---

[← 홈](Home-ko)

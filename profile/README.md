<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Team-JHF-Patch/.github/main/profile/assets/banner-dark.svg?v=2" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Team-JHF-Patch/.github/main/profile/assets/banner-light.svg?v=2" />
    <img alt="Team JHF Korean Patch Organization Banner" src="https://raw.githubusercontent.com/Team-JHF-Patch/.github/main/profile/assets/banner-light.svg?v=2" width="100%" />
  </picture>
  <p>고전 PC 게임의 비공식 한국어 패치, 현대 Windows 호환성 런처, 현지화 및 QA 오픈소스 도구를 개발하고 배포하는 Team JHF의 한글화 조직입니다.</p>
</div>

<div align="center">

[![Team JHF · Korean Patch][org-shield]][org-url]
[![Platform · Windows / Steam][platform-shield]][repos-url]
[![Open-Source Tools · MIT][oss-shield]][oss-anchor]
[![Contact · contact@earlydreamer.dev][contact-shield]][contact-url]

</div>

<div align="center">
  <a href="#한국어-패치">한국어 패치</a> &middot;
  <a href="#호환성-런처">호환성 런처</a> &middot;
  <a href="#현지화-및-qa-도구">현지화·QA 도구</a> &middot;
  <a href="#배포-원칙과-권리-고지">배포 원칙과 권리 고지</a> &middot;
  <a href="#문의">문의</a>
</div>

---

## 한국어 패치

| 프로젝트 | 대상 | 최신 릴리스 | 주요 내용 |
| --- | --- | --- | --- |
| Wind Fantasy 3 ([`wf3-kr-release`](https://github.com/Team-JHF-Patch/wf3-kr-release)) | Windows · Steam | [![wf3-release][wf3-shield]][wf3-release-url] | 본편과 외전 텍스트 번역, 스킬트리 및 메뉴 그래픽 한글화, 18px 전용 한글 폰트, 고DPI·창모드 보정 및 설정 런처 |
| Wind Fantasy 4 ([`wf4-kr-release`](https://github.com/Team-JHF-Patch/wf4-kr-release)) | Windows · Steam | [![wf4-release][wf4-shield]][wf4-release-url] | 비공식 한국어 패치 공개 베타, 전용 패치 런처, 원본 복원·세이브 복구 및 오류 보고 패키지 생성 지원 |

## 호환성 런처

| 프로젝트 | 필요 환경 | 최신 릴리스 | 주요 내용 |
| --- | --- | --- | --- |
| Wind Fantasy 1 ([`wf-1-kr-launcher`](https://github.com/Team-JHF-Patch/wf-1-kr-launcher)) | 한국어판 + Steam 대만판 | [![wf1-release][wf1-shield]][wf1-release-url] | 한국어판 데이터를 Steam Win10 클라이언트에 적용, CP949 텍스트 보정, DirectDraw 화면 설정 및 원본 복구 |
| Wind Fantasy SP ([`wf-sp-kr-launcher`](https://github.com/Team-JHF-Patch/wf-sp-kr-launcher)) | 한국어판 + Steam 대만판 | [![wfsp-release][wfsp-shield]][wfsp-release-url] | 한국어판 데이터 적용, 후반부 `stage`·FY성 `man` 버그 보정, CP949·`TextOutA` 보정, 런처 자동 업데이트 |
| 파이널 택틱스 ([`finaltactics-startup-patch`](https://github.com/Team-JHF-Patch/finaltactics-startup-patch)) | 한국어 Windows판 보유자 | [![ft-release][ft-shield]][ft-release-url] | 초반 이벤트 멈춤·클릭 선입력·Indeo/AVI 초기화 문제 보정, DirectDraw 호환 래퍼·해상도·FPS 설정 및 원본 복구 |

## 현지화 및 QA 도구

| 저장소 | 호환 환경 | 버전 · 라이선스 | 주요 내용 |
| --- | --- | --- | --- |
| JHF KR Patch Skill ([`jhf-kr-patch-skill`](https://github.com/Team-JHF-Patch/jhf-kr-patch-skill)) | Claude Code · Codex · `.agents/skills/` | [![skill-release][skill-shield]][skill-release-url] [![MIT][mit-shield]][skill-license-url] | PC·레거시 게임 한국어 패치 스캐폴딩 절차, 읽기 전용 구조 스캐너, 단계별 상태 점검기 |
| Freefall QA ([`freefall-qa`](https://github.com/Team-JHF-Patch/freefall-qa)) | Claude Code · Codex · Windows | [![ffqa-version][ffqa-shield]][ffqa-url] [![MIT][mit-shield]][ffqa-license-url] | Windows 게임·GUI 앱 백그라운드 캡처와 조작, 범용 D3D9 백버퍼 자동 캡처, Frida 어댑터 및 VLM 현지화 QA 파이프라인 |

## 배포 원칙과 권리 고지

> [!IMPORTANT]
> 이 조직의 공개 저장소와 배포 패키지는 게임 본편, 실행 파일, 원본 게임 리소스를 포함하지 않습니다. 모든 패치와 런처는 사용자가 정당하게 보유한 원본 게임에 적용해야 합니다.

- 이 조직이 배포하는 패치와 런처는 원저작권자와 제휴하거나 승인을 받지 않은 비공식 배포물입니다. 원본 게임의 명칭, 실행 파일, 데이터, 이미지, 음악, 상표의 권리는 각 원저작권자에게 있습니다.
- 원저작권자의 요청이 있으면 예고 없이 공개를 중단할 수 있습니다.
- 오픈소스 도구(`jhf-kr-patch-skill`, `freefall-qa`)는 MIT 라이선스로 배포되며 DRM과 안티치트 우회를 지원하지 않습니다.
- 각 패치와 도구의 상세 주의사항 및 서드파티 고지는 개별 저장소의 `README.md`, `LICENSES.md`, `NOTICE`를 기준으로 합니다.

## 문의

- 개별 패치, 런처, 도구의 버그 제보와 개선 의견은 해당 저장소의 GitHub Issues로 받습니다.
- 저작권 관련 문의와 조직 전반 연락은 [`contact@earlydreamer.dev`](mailto:contact@earlydreamer.dev)로 보내 주세요.

[org-shield]: https://img.shields.io/badge/Team_JHF-Korean_Patch-5B5BD6?style=flat-square
[org-url]: https://github.com/Team-JHF-Patch
[platform-shield]: https://img.shields.io/badge/Platform-Windows_%2F_Steam-1F2937?style=flat-square
[repos-url]: https://github.com/orgs/Team-JHF-Patch/repositories
[oss-shield]: https://img.shields.io/badge/Open--Source_Tools-MIT-2563EB?style=flat-square
[oss-anchor]: #현지화-및-qa-도구
[contact-shield]: https://img.shields.io/badge/Contact-contact%40earlydreamer.dev-0F766E?style=flat-square
[contact-url]: mailto:contact@earlydreamer.dev

[wf3-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf3-kr-release?include_prereleases&style=flat-square&label=release&color=5B5BD6
[wf3-release-url]: https://github.com/Team-JHF-Patch/wf3-kr-release/releases/latest
[wf4-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf4-kr-release?include_prereleases&style=flat-square&label=beta&color=2563EB
[wf4-release-url]: https://github.com/Team-JHF-Patch/wf4-kr-release/releases/latest
[wf1-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf-1-kr-launcher?include_prereleases&style=flat-square&label=beta&color=2563EB
[wf1-release-url]: https://github.com/Team-JHF-Patch/wf-1-kr-launcher/releases/latest
[wfsp-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf-sp-kr-launcher?include_prereleases&style=flat-square&label=beta&color=2563EB
[wfsp-release-url]: https://github.com/Team-JHF-Patch/wf-sp-kr-launcher/releases/latest
[ft-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/finaltactics-startup-patch?include_prereleases&style=flat-square&label=release&color=5B5BD6
[ft-release-url]: https://github.com/Team-JHF-Patch/finaltactics-startup-patch/releases/latest
[skill-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/jhf-kr-patch-skill?include_prereleases&style=flat-square&label=release&color=5B5BD6
[skill-release-url]: https://github.com/Team-JHF-Patch/jhf-kr-patch-skill/releases/latest
[mit-shield]: https://img.shields.io/badge/license-MIT-2563EB?style=flat-square
[skill-license-url]: https://github.com/Team-JHF-Patch/jhf-kr-patch-skill/blob/main/LICENSE
[ffqa-shield]: https://img.shields.io/badge/version-0.1.0-5B5BD6?style=flat-square
[ffqa-url]: https://github.com/Team-JHF-Patch/freefall-qa
[ffqa-license-url]: https://github.com/Team-JHF-Patch/freefall-qa/blob/main/LICENSE

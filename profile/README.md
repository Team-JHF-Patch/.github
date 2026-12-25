<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Team-JHF-Patch/.github/main/profile/assets/banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Team-JHF-Patch/.github/main/profile/assets/banner-light.png" />
    <img alt="Team JHF Korean Patch Organization Banner" src="https://raw.githubusercontent.com/Team-JHF-Patch/.github/main/profile/assets/banner-light.png" width="100%" />
  </picture>
  <p>고전 PC 게임의 비공식 한국어 패치, 현대 Windows 호환성 런처, 현지화 및 QA 오픈소스 도구를 개발하고 배포하는 Team JHF의 한글화 조직입니다.</p>
</div>

<div align="center">

[![Team JHF · KR Patch][org-shield]][org-url] [![Windows · Steam][platform-shield]][repos-url] [![Tools · MIT][oss-shield]][oss-anchor] [![Contact · contact@earlydreamer.dev][contact-shield]][contact-url]

</div>

<div align="center">
  <a href="#한국어-패치">한국어 패치</a> &middot;
  <a href="#호환성-런처">호환성 런처</a> &middot;
  <a href="#현지화-및-qa-도구">현지화 및 QA 도구</a> &middot;
  <a href="#배포-원칙과-권리-고지">배포 원칙과 권리 고지</a> &middot;
  <a href="#문의">문의</a>
</div>

---

## 한국어 패치

Steam Windows 버전에 적용하는 비공식 한국어 패치입니다.

| 프로젝트 | 내용 | 릴리스 |
| :--- | :--- | ---: |
| [**Wind&nbsp;Fantasy&nbsp;3**](https://github.com/Team-JHF-Patch/wf3-kr-release) | 본편·외전 번역, 스킬트리·메뉴 그래픽 한글화, 18px 전용 폰트, 창모드·고DPI 보정 | [![wf3-release][wf3-shield]][wf3-release-url] |
| [**Wind&nbsp;Fantasy&nbsp;4**](https://github.com/Team-JHF-Patch/wf4-kr-release) | 공개 베타 패치, 전용 런처, 원본 복원·세이브 복구, 오류 보고 패키지 지원 | [![wf4-release][wf4-shield]][wf4-release-url] |

## 호환성 런처

보유 중인 정식 발매본을 최신 Windows·Steam 환경에서 실행하도록 보정하는 런처입니다.

| 프로젝트 | 내용 | 릴리스 |
| :--- | :--- | ---: |
| [**Wind&nbsp;Fantasy&nbsp;1**](https://github.com/Team-JHF-Patch/wf-1-kr-launcher) | 한국어판 데이터 Steam 대만판 Win10 적용, CP949·화면 설정 및 원본 복구 | [![wf1-release][wf1-shield]][wf1-release-url] |
| [**Wind&nbsp;Fantasy&nbsp;SP**](https://github.com/Team-JHF-Patch/wf-sp-kr-launcher) | 한국어판 데이터 Steam 대만판 적용, `stage`·`man`·CP949·`TextOutA` 보정, 자동 업데이트 | [![wfsp-release][wfsp-shield]][wfsp-release-url] |
| [**파이널&nbsp;택틱스**](https://github.com/Team-JHF-Patch/finaltactics-startup-patch) | 한국어판 초반 멈춤·클릭 선입력·Indeo/AVI 우회, DirectDraw 래퍼, 해상도·FPS 설정, 원본 복구 | [![ft-release][ft-shield]][ft-release-url] |

## 현지화 및 QA 도구

Claude Code, Codex 등 에이전트 하네스에서 사용하는 MIT 라이선스 오픈소스 도구입니다.

| 도구 | 내용 | 버전 |
| :--- | :--- | ---: |
| [**JHF&nbsp;KR&nbsp;Patch&nbsp;Skill**](https://github.com/Team-JHF-Patch/jhf-kr-patch-skill) | PC·레거시 게임 한국어 패치 스캐폴딩, 읽기 전용 구조 스캐너, 단계별 점검기 | [![skill-release][skill-shield]][skill-release-url] |
| [**Freefall&nbsp;QA**](https://github.com/Team-JHF-Patch/freefall-qa) | Windows 게임·GUI 백그라운드 캡처·조작, 범용 D3D9 백버퍼 캡처 및 VLM 현지화 QA | [![ffqa-version][ffqa-shield]][ffqa-url] |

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

[org-shield]: https://img.shields.io/badge/Team_JHF-KR_Patch-5B5BD6?style=flat-square
[org-url]: https://github.com/Team-JHF-Patch
[platform-shield]: https://img.shields.io/badge/Windows-Steam-1F2937?style=flat-square
[repos-url]: https://github.com/orgs/Team-JHF-Patch/repositories
[oss-shield]: https://img.shields.io/badge/Tools-MIT-2563EB?style=flat-square
[oss-anchor]: #현지화-및-qa-도구
[contact-shield]: https://img.shields.io/badge/Contact-contact%40earlydreamer.dev-0F766E?style=flat-square
[contact-url]: mailto:contact@earlydreamer.dev

[wf3-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf3-kr-release?include_prereleases&style=flat-square&label=&color=5B5BD6
[wf3-release-url]: https://github.com/Team-JHF-Patch/wf3-kr-release/releases/latest
[wf4-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf4-kr-release?include_prereleases&style=flat-square&label=&color=2563EB
[wf4-release-url]: https://github.com/Team-JHF-Patch/wf4-kr-release/releases/latest
[wf1-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf-1-kr-launcher?include_prereleases&style=flat-square&label=&color=2563EB
[wf1-release-url]: https://github.com/Team-JHF-Patch/wf-1-kr-launcher/releases/latest
[wfsp-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/wf-sp-kr-launcher?include_prereleases&style=flat-square&label=&color=2563EB
[wfsp-release-url]: https://github.com/Team-JHF-Patch/wf-sp-kr-launcher/releases/latest
[ft-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/finaltactics-startup-patch?include_prereleases&style=flat-square&label=&color=5B5BD6
[ft-release-url]: https://github.com/Team-JHF-Patch/finaltactics-startup-patch/releases/latest
[skill-shield]: https://img.shields.io/github/v/release/Team-JHF-Patch/jhf-kr-patch-skill?include_prereleases&style=flat-square&label=&color=5B5BD6
[skill-release-url]: https://github.com/Team-JHF-Patch/jhf-kr-patch-skill/releases/latest
[ffqa-shield]: https://img.shields.io/badge/-v0.1.0-5B5BD6?style=flat-square
[ffqa-url]: https://github.com/Team-JHF-Patch/freefall-qa

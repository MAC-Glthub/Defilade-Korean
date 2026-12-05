# Defilade 데모 비공식 한글패치

Steam판 **Defilade Demo v0.1.212**의 메뉴, 튜토리얼, 건설·생산 카드, 유닛 상태창, 전투 알림과 무전 자막을 한국어로 표시하는 팬 번역입니다.

## 다운로드

이 저장소의 **Releases**에서 **v0.5.8**의 ZIP 파일을 받으세요. ZIP에는 한국어 모드, 설치 안내, 파일 검증용 `SHA256.json`이 들어 있습니다.

## 호환 버전

| 항목 | 검증 환경 |
| --- | --- |
| 게임 | Windows용 Steam Defilade Demo v0.1.212 · 빌드 27136715 |
| 모드 로더 | DefiladeSE 1.0.0 |
| 한국어 패치 | v0.5.8 |

## 설치

1. Steam에서 **Defilade 데모**를 설치합니다. [Defilade Steam 페이지](https://store.steampowered.com/app/5246700/Defilade/)
2. 제작자 페이지의 안내에 따라 **DefiladeSE 1.0.0**을 설치합니다. [DefiladeSE 다운로드](https://www.nexusmods.com/defilade/mods/3)
3. 게임을 종료한 뒤, 한글패치 ZIP의 `mods/defilade_korean` 폴더를 게임 설치 폴더의 `mods` 안에 복사합니다. 기존 패치를 업데이트하는 경우 해당 폴더를 먼저 백업합니다.
4. Steam에서 데모를 실행하고 **F9 → Mods & Settings**에서 **Defilade 한국어 v0.5.8**이 켜져 있는지 확인합니다.

설치가 끝나면 게임 폴더 안에 다음 두 파일이 있습니다.

```text
mods/
└── defilade_korean/
    ├── main.gd
    └── mod.json
```

패치를 제거하려면 게임을 종료하고 `mods/defilade_korean` 폴더를 게임 폴더 밖으로 옮기세요.

## 번역 오류 제보

영어로 남아 있는 문구, 어색한 번역, 글자 잘림을 발견하면 GitHub의 **Issues** 탭에 아래 내용을 남겨 주세요.

- 게임과 한국어 패치 버전
- 문제가 나타난 화면과 재현 방법
- 화면에 표시된 문구 또는 스크린샷

## 크레딧

- **Defilade** 제작·배급은 [RBGames](https://store.steampowered.com/app/5246700/Defilade/)가 맡았습니다.
- **DefiladeSE**는 [P3LAY](https://www.nexusmods.com/defilade/mods/3)가 제작했습니다.
- 이 패치는 AI 번역 보조와 수동 검수를 거친 비공식 팬 번역입니다.

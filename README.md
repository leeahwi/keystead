<div align="center">

<img src="site/assets/logo.svg" width="96" alt="Keystead 아이콘">

# Keystead

**비밀번호를 내 컴퓨터에만 둬요**

### [내려받기 →](https://github.com/leeahwi/keystead/releases/latest)

macOS 14 이상 · Windows 10/11

[소개 페이지](https://leeahwi.github.io/keystead/) · **한국어** · [English](README.en.md)

</div>

<br>

<img src="site/assets/shots/main.webp" alt="Keystead 메인 화면: 왼쪽에 항목 목록, 오른쪽에 고른 항목의 ‘비밀번호 복사’ 버튼과 아이디 · 일회용 코드">

<sub>예시 데이터를 넣어 찍은 화면이에요.</sub>

## 이래서 좋아요

- **밖으로 나가지 않아요.** 서버도 계정도 없어요.
- **파일만으로는 못 열어요.** 마스터 비밀번호와 비밀 키가 둘 다 필요해요.
- **바로 복사해요.** <kbd>⇧⌥Space</kbd>를 누르고 두세 글자, <kbd>↵</kbd>.

<img src="site/assets/gifs/quick-search.gif" width="480" alt="빠른 검색: 단축키로 창을 열고 몇 글자 친 뒤 엔터로 비밀번호를 복사해요">

## 시작하기

1. [최신 릴리스](https://github.com/leeahwi/keystead/releases/latest)에서 받아요. Mac은 `.dmg`, Windows는 `setup.exe`예요.
2. 처음 한 번은 OS가 막아요. Mac은 우클릭 → **열기**, Windows는 **추가 정보 → 실행**을 눌러요.
3. 아래 세 단계를 마치면 끝이에요.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-setup-dark.webp">
  <img src="site/assets/shots/diagram-setup.webp" alt="처음 설정 세 단계: 1 마스터 비밀번호를 두 번 입력해요. 2 비밀 키를 종이에 적고 마지막 4글자로 확인해요. 3 인증 앱으로 QR을 찍고 6자리 코드를 넣어요">
</picture>

> [!IMPORTANT]
> **비밀 키를 적은 종이는 컴퓨터와 다른 곳에 두세요.** 잃어버리면 개발자도 금고를 열어 드릴 수 없어요.

## 할 수 있는 것

| 기능 | 이렇게 써요 |
| --- | --- |
| **빠른 검색** | 어느 앱에서든 단축키로 찾아요. 잠겨 있으면 그 자리에서 풀어요 |
| **지문 · 얼굴** | Touch ID, Windows Hello로 열어요 |
| **여러 컴퓨터** | 금고 파일을 iCloud Drive 같은 폴더에 두고 같이 써요 |
| **스페이스** | 회사 · 개인처럼 나눠요 |
| **만들기 · 점검** | 비밀번호를 만들고, 약하거나 겹치면 알려 줘요 |
| **일회용 코드** | 사이트 OTP의 6자리를 보여 줘요 |
| **로그인 방법** | Google · 카카오 같은 연동 로그인을 적어 둬요 |

> [!NOTE]
> Windows 앱은 실제 PC에서 아직 다 확인하지 못했어요. 이상한 점은 [이슈](https://github.com/leeahwi/keystead/issues)로 알려 주세요.

## 어떻게 지키나요

금고는 암호화한 파일 하나예요. Argon2id와 AES-256-GCM을 써요.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-where-dark.webp">
  <img src="site/assets/shots/diagram-where.webp" alt="무엇이 어디에 있나요: 머릿속에 마스터 비밀번호, 종이에 비밀 키, 휴대폰에 인증 앱, 컴퓨터에 잠긴 금고 파일. 서버와 계정은 없어요">
</picture>

**이런 건 못 막아요.**

- 악성코드에 이미 장악된 컴퓨터
- 잠금을 푼 채 자리를 비운 컴퓨터
- 복사해 둔 몇 초 동안 다른 앱이 클립보드를 읽는 것
- 파일 · 비밀번호 · 비밀 키를 모두 가진 사람. 휴대폰 코드는 앱이 하는 확인이라 여기까지 막지는 못해요

<details>
<summary><b>무엇을 어떻게 막는지 자세히</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-encryption-dark.webp">
  <img src="site/assets/shots/diagram-encryption.webp" alt="금고가 열리는 순서: 마스터 비밀번호를 Argon2id로 섞고 비밀 키와 HKDF-SHA256으로 합쳐 잠금 키를 만들어요. 잠금 키로 금고 열쇠를 꺼내 AES-256-GCM으로 내용을 열어요">
</picture>

| 막는 것 | 방법 |
| --- | --- |
| 비밀번호 대입 | Argon2id(메모리 512 MiB). 더 약한 설정의 파일은 열지 않아요 |
| 파일 유출 | 128비트 비밀 키가 비밀번호와 함께 열쇠를 만들어요 |
| 내용 노출 | AES-256-GCM. 제목 · 주소 · 메모까지 암호화해요 |
| 파일 고치기 | 한 글자만 바뀌어도 열리지 않아요 |
| 옛 파일로 바꿔치기 | 연 파일이 마지막보다 오래됐으면 경고해요 |
| 연속 실패 | 3번째부터 기다리는 시간이 늘어요(최대 15분) |
| 클립보드 | 정한 시간 뒤 지우고, 클립보드 기록에 남기지 않게 표시해요 |
| 자리 비움 | 잠자기 · 화면 잠금 · 정한 시간이 지나면 잠가요 |
| 지문 · 얼굴 | 3일이 지나거나 다시 켜면 비밀번호를 물어요. Windows Hello는 PIN으로도 돼요 |
| 가짜 배포 | 릴리스마다 서명해요 |

</details>

## 백업 · 이동 · 복원

금고는 파일 하나라서 그 파일만 챙기면 돼요.

<details>
<summary><b>백업과 컴퓨터 옮기기</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-backup-dark.webp">
  <img src="site/assets/shots/diagram-backup.webp" alt="백업은 두 가지: 금고 파일 하나(vault.svlt)와 비밀 키 종이. 앱도 저장할 때마다 직전 판을 10개까지 남겨요">
</picture>

설정 → **금고 파일 따로 저장**으로 백업해요. 두 컴퓨터를 같이 쓰려면 설정 → **금고 파일 위치**에서 같은 폴더를 골라요. 옮기기만 할 때는 이렇게 해요.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-move-dark.webp">
  <img src="site/assets/shots/diagram-move.webp" alt="옮기기 네 단계: 1 옛 컴퓨터의 vault.svlt를 복사해요. 2 새 컴퓨터에 Keystead를 설치만 해요. 3 홈 폴더의 .securevault에 vault.svlt를 넣어요. 4 열고 비밀 키 · 마스터 비밀번호 · 휴대폰 코드를 넣어요">
</picture>

</details>

<details>
<summary><b>되돌리기와 잃어버렸을 때</b></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-restore-dark.webp">
  <img src="site/assets/shots/diagram-restore.webp" alt="되돌리기: 설정 → 예전 상태로 되돌리기에서 판을 골라요. 앱이 열리지 않으면 backups에서 원하는 판을 vault.svlt로 복사해요">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/shots/diagram-lost-dark.webp">
  <img src="site/assets/shots/diagram-lost.webp" alt="잃어버렸을 때: 비밀 키 종이는 비상 키트에서 다시 적어요. 컴퓨터는 종이와 파일 백업으로 다시 열어요. 휴대폰은 다시 등록해요. 마스터 비밀번호는 되찾을 수 없어요">
</picture>

되돌린 적이 없는데 **마지막으로 연 것보다 오래된 금고예요**라고 뜨면 **열지 않기**를 누르고 파일을 확인해 주세요.

</details>

## 더 보기

<details>
<summary><b>받은 파일이 진짜인지 확인하기</b></summary>

<br>

받은 파일을 한 폴더에 모으고, 이 저장소를 내려받아 확인 스크립트를 실행해요.

```sh
scripts/verify-release.sh ~/Downloads/keystead-v0.10.2
```

```powershell
powershell -ExecutionPolicy Bypass -File scripts\verify-release.ps1 -Dir $HOME\Downloads\keystead-v0.10.2
```

`모두 확인했습니다`가 나오면 진짜예요. 폴더 이름의 버전이 서명된 버전과 다르면 실패해요. 이 저장소의 [릴리스](https://github.com/leeahwi/keystead/releases)가 아닌 곳에서 받은 파일은 열지 마세요. 공개 키는 [.github/release-signing/](.github/release-signing/)에 있어요.

| 키 | 지문 | 쓰는 판 |
| --- | --- | --- |
| 두 번째 Mac 보안 칩 키 | `SHA256:nOJ0nwGmV/QysocCznw0uqqtTh7auiAS8fI6Rl6gHyQ` | v0.9.1부터 |
| 노트북 보안 칩 키 | `SHA256:AQwd7gTjutxsdxShSYdAQoP+qquJb1K7X8AofRSubAU` | v0.8.0부터 |
| 이전 노트북 키 | `SHA256:U6EENbTlPu90iiZSQjBSImelxY60hD9BujDdZLhk8E8` | v0.5.3 ~ v0.7.0 (지금은 받지 않아요) |
| CI 키 | `SHA256:haNkzmNl/aFJ/FKWVIBcqGHoHASlxSDlGGcNnhb8HbA` | 2026-11-09부터 받지 않아요 |
| 이전 키 | `SHA256:FjJfSvHqxzn5u+Z4cipjFMkOqINdKrHPBrIj8wC6HVY` | v0.2.2 ~ v0.5.2 (지금은 받지 않아요) |

</details>

<details>
<summary><b>단축키</b></summary>

<br>

| 하는 일 | macOS | Windows |
| --- | --- | --- |
| 빠른 검색 | <kbd>⇧⌥Space</kbd> | <kbd>Alt+Shift+Space</kbd> |
| 검색칸 | <kbd>⌘F</kbd> | <kbd>Ctrl+F</kbd> |
| 전체 · 스페이스 | <kbd>⌘0</kbd> · <kbd>⌘1~9</kbd> | <kbd>Ctrl+0</kbd> · <kbd>Ctrl+1~9</kbd> |
| 비밀번호 · 아이디 복사 | <kbd>⇧⌘C</kbd> · <kbd>⌘B</kbd> | <kbd>Ctrl+Shift+C</kbd> · <kbd>Ctrl+B</kbd> |
| 새 항목 · 편집 | <kbd>⌘N</kbd> · <kbd>⌘E</kbd> | <kbd>Ctrl+N</kbd> · <kbd>Ctrl+E</kbd> |
| 잠그기 | <kbd>⌘L</kbd> | <kbd>Ctrl+L</kbd> |

창을 닫아도 앱은 켜져 있어요. 완전히 끄려면 Mac은 <kbd>⌘Q</kbd>, Windows는 알림 영역 아이콘에서 끝내요.

</details>

<details>
<summary><b>앱과 데이터 지우기</b></summary>

<br>

| | macOS | Windows |
| --- | --- | --- |
| 앱 | Keystead를 휴지통으로 | 설정 → 앱에서 제거 |
| 금고와 설정 | `~/.securevault/` 삭제 | `%USERPROFILE%\.securevault\` 삭제 |
| 비밀 키 | 키체인 접근에서 `securevault` 항목 삭제 | 자격 증명 관리자에서 `securevault` 항목 삭제 |

</details>

## 문의

문제는 [이슈](https://github.com/leeahwi/keystead/issues)로, 보안 문제는 [보안 정책](SECURITY.md)대로 알려 주세요.

아무 정보도 모으지 않아요. 이 저장소에는 릴리스 파일, 소개 페이지, 확인 스크립트만 있어요. [Apache License 2.0](LICENSE) · [NOTICE](NOTICE) · © 2026 leeAhwi

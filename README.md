# 제자리 (Jejari)

잠자기에서 깨어나거나 외장 모니터를 뺐다 꽂으면 창이 한쪽으로 몰려 있습니다.
**제자리**는 그 창들을 원래 있던 데스크탑(Space)·모니터·위치·크기로 되돌립니다.
평소에는 키보드만으로 창을 반쪽·4분할·최대화·다른 모니터로 옮기는 타일링 도구입니다.
단축키 기본값은 Rectangle과 같아서 갈아타도 손이 헷갈리지 않습니다.

착착웍스(Chakchak Works)의 macOS 메뉴 막대 앱입니다.
이 저장소는 **배포 채널**입니다 — 내려받기, 업데이트 피드, 문의를 여기서 처리합니다.

## 내려받기

[Releases](https://github.com/ulBible/jejari-releases/releases)에서 최신 `Jejari-x.y.z.dmg`를 받아
앱을 `응용 프로그램`으로 끌어다 놓으면 됩니다. Developer ID 서명·공증(notarization)을 마친 빌드입니다.

## 요구 사항

- Apple Silicon 맥 (M1 이상)
- macOS 14 (Sonoma) 이상
- **손쉬운 사용(Accessibility)** 권한 — 창을 읽고 옮기려면 반드시 필요합니다. 첫 실행 온보딩이 안내합니다.
- 한국어 · 영어

## 기능

- **복원** — 창의 위치·크기·소속 데스크탑을 주기적으로 기록해 두었다가, 잠자기 해제·디스플레이 구성 변경 뒤 흐트러진 창을 되돌립니다. 앱을 껐다 켠 뒤라면 제목으로 다시 찾습니다.
- **타일링** — 왼쪽/오른쪽/위/아래 반쪽, 4분할, 세로 3분할, 최대화(토글), 가운데, 다음/이전 모니터, 되돌리기. 단축키는 모두 바꿀 수 있습니다.
- **자동 업데이트** — Sparkle로 새 버전을 알려주고 앱 안에서 바로 올립니다.

## 라이선스 · 가격

설치 후 **14일 무료 체험**, 이후 계속 쓰려면 라이선스가 필요합니다.
체험이 끝나도 기록은 계속 돌기 때문에, 나중에 인증하면 돌아갈 자리가 남아 있습니다.

- 제품 페이지: <https://chakchak.works/apps/jejari>
- 구매: **준비 중** (coming soon)

## 개인정보

- 수집하는 개인정보가 **없습니다**. 창 제목·위치·스냅샷은 이 맥 안에만 저장되고 서버로 보내지 않습니다.
- 네트워크는 두 가지에만 씁니다: **라이선스 확인**과 **업데이트 확인**.
- 자세한 내용은 [PRIVACY.md](PRIVACY.md).

## 알려진 제한

- **복원할 때 화면이 데스크탑을 옮겨 다닙니다 (창 하나에 약 2초).** macOS에서 다른 앱의 창을 다른
  데스크탑으로 옮기려면 그 데스크탑으로 실제로 전환해야 합니다 — SIP를 끄지 않고 창을 옮길 수 있는
  유일한 방법이라 눈에 보이는 전환은 피할 수 없습니다. 복원이 끝나면 원래 보던 데스크탑으로 돌아옵니다.
- 전체 화면(풀스크린) 창과 최소화된 창은 복원 대상이 아닙니다.
- 데스크탑 복원은 macOS 비공개 API에 기댑니다. 메이저 업데이트에서 이 API가 바뀌면 데스크탑 복원만
  멈추고 타일링·위치·크기 복원은 그대로 동작합니다(앱이 시작할 때 가용 여부를 확인해 메뉴에 표시합니다).

## 문의 · 버그 제보

이 저장소의 [Issues](https://github.com/ulBible/jejari-releases/issues)로 남겨 주세요.

---

# Jejari — window restore & keyboard tiling for macOS

Wake your Mac or replug an external display, and your windows are all piled onto one screen.
**Jejari** puts them back where they were — original desktop (Space), display, position and size.
The rest of the time it is a keyboard tiler: halves, quarters, thirds, maximize, move to the next
display. The default shortcuts match Rectangle, so switching costs you no muscle memory.

A menu bar app by Chakchak Works. This repository is the **distribution channel** — downloads,
the update feed, and support.

## Download

Grab the latest `Jejari-x.y.z.dmg` from [Releases](https://github.com/ulBible/jejari-releases/releases)
and drag the app into `Applications`. Builds are signed with a Developer ID and notarized by Apple.

## Requirements

- Apple Silicon Mac (M1 or later)
- macOS 14 (Sonoma) or later
- **Accessibility** permission — required to read and move windows. Onboarding walks you through it.
- Korean · English

## Features

- **Restore** — periodically snapshots each window's position, size and desktop, then restores the
  displaced ones after wake or a display change. Windows are re-matched by title if the app restarted.
- **Tiling** — left/right/top/bottom halves, quarters, vertical thirds, maximize (toggle), center,
  next/previous display, undo. Every shortcut is rebindable.
- **Auto-updates** — Sparkle notifies you and updates in place.

## License & pricing

**14-day free trial**, then a license is required to keep using it. Snapshotting keeps running even
after the trial ends, so there is still somewhere to restore to once you activate.

- Product page: <https://chakchak.works/apps/jejari>
- Buy: **coming soon**

## Privacy

- **No data collection.** Window titles, positions and snapshots stay on your Mac.
- The network is used for exactly two things: **license validation** and **update checks**.
- Details in [PRIVACY.md](PRIVACY.md).

## Known limitation

- **Restoring visibly switches desktops — about 2 seconds per window.** On macOS, moving another
  app's window to a different desktop requires actually switching to that desktop; it is the only way
  to do this without disabling SIP, so the visible switching is unavoidable. Jejari returns you to the
  desktop you were on when it finishes.
- Full-screen and minimized windows are not restored.
- Desktop restore relies on a private macOS API. If a major macOS update changes it, only desktop
  restore stops; tiling and position/size restore keep working (the app checks at launch and says so
  in the menu).

## Support

Open an issue in this repository: [Issues](https://github.com/ulBible/jejari-releases/issues).

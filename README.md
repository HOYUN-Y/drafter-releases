# Drafter for macOS

Drafter는 Markdown, TXT, RTF를 편집하는 macOS 앱입니다. macOS 15 이상을 지원합니다.

[최신 릴리스와 다운로드](https://github.com/HOYUN-Y/drafter-releases/releases/latest)

## Homebrew로 설치

```sh
brew install --cask hoyun-y/drafter/drafter
```

업데이트 명령과 설치 안내는 [Drafter Homebrew Tap](https://github.com/HOYUN-Y/homebrew-drafter)에서 확인할 수 있습니다.

## DMG로 설치

릴리스에서 DMG와 SHA-256 파일을 내려받으세요. DMG를 연 뒤 `Drafter.app`을 응용 프로그램 폴더로 끌어놓으면 됩니다. 두 파일을 같은 폴더에 두면 터미널에서 `shasum -a 256 -c Drafter-0.1.1.dmg.sha256`으로 0.1.1 DMG의 해시를 확인할 수 있습니다.

Drafter 공개판은 ad-hoc 서명을 사용하며 Apple 공증 없이 배포됩니다. macOS가 첫 실행을 막으면 다운로드 출처와 해시를 확인한 후 앱별 실행 확인을 진행할 수 있습니다. [Apple의 앱 실행 안내](https://support.apple.com/ko-kr/102445)

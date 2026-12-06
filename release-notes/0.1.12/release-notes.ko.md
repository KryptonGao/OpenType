[English](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.md) · [简体中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hans.md) · [繁體中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hant.md) · [日本語](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ja.md) · [한국어](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ko.md)

# OpenType 0.1.12 (13)

유지 보수 릴리스입니다. 화면 질문은 무엇이 전송되는지 정확히 설명하고, 이미지 검색의 임시 파일은 더 안전하게 정리됩니다.

> **시스템 요구 사항: macOS 26.0+ · Apple 실리콘(arm64)**

## 새로운 기능과 개선

- **화면 질문의 개인정보 설명을 정확하게**: **설정 → 화면 질문 → 개인정보 보호 및 권한**에 Mac 밖으로 나가는 내용이 구체적으로 표시됩니다. 질문을 제출하면 선택한 이미지와 질문이 설정한 AI 서비스로 전송되며, 웹 검색이 활성화된 경우 DeepSeek `deepseek-flash`로 전송됩니다. 스크린샷은 ‘기록’에 저장되지 않고, ‘텍스트 저장’을 끄면 새 기록에는 통계만 저장됩니다.
- **이미지 검색 임시 파일을 더 안전하게**: 스크린샷이 담겨 브라우저에서 열리는 로컬 HTML 파일은 사용자별로 분리된 비공개 임시 폴더(디렉터리 `0700`, 파일 `0600`)에 만들어지며, OpenType은 자신이 만든 파일만 다룹니다. 남은 파일은 앱 시작 시와 새 검색 전에 정리되고, 각 파일은 약 2분 뒤 자동으로 삭제됩니다. 심볼릭 링크는 거부하므로 정리 과정이 디스크의 다른 파일에 영향을 주지 않습니다.
- **개인정보 문서 업데이트**: 5개 언어 README와 `docs/privacy-and-security.md`에 모든 전송 대상이 나열됩니다. 웹 검색을 켜거나 끈 상태의 화면 질문, Google Lens 또는 Bing을 통한 이미지 검색을 포함하며, Mac에 남는 데이터도 함께 밝힙니다.

## 시스템 요구 사항

- **macOS 26.0 이상**.
- **Apple 실리콘(arm64) 전용**이며 Intel Mac은 지원하지 않습니다.
- 시스템 설정의 「개인정보 보호 및 보안」에서 **마이크**, **손쉬운 사용**, **입력 모니터링** 권한을 허용해야 합니다. 화면 질문에는 **화면 기록** 권한도 필요합니다.
- Alibaba Cloud Bailian 또는 DeepSeek(음성 인식)의 API 키와, 선택한 LLM 서비스의 API 키를 직접 준비해야 합니다.

## 설치 및 업그레이드

0.1.3 이상을 사용 중이라면 앱 안에서 업데이트할 수 있습니다(설정 → 업데이트 확인). 그렇지 않다면 `OpenType-0.1.12-arm64.dmg`(또는 `OpenType-0.1.12-arm64.zip`)를 내려받아 `OpenType.app`을 「응용 프로그램」 폴더로 끌어다 놓아 이전 버전을 교체하세요.

이 빌드는 자체 서명 인증서로 서명되었고 Apple의 공증을 받지 않았으므로, 처음 실행할 때 Gatekeeper가 차단합니다. 다음 중 하나로 허용하세요.

- 시스템 설정 → 개인정보 보호 및 보안에서 「그래도 열기」를 클릭합니다.
- 또는 터미널에서 다음을 실행합니다.

```bash
xattr -dr com.apple.quarantine /Applications/OpenType.app
```

> 같은 인증서로 서명된 업그레이드라면 이미 허용한 손쉬운 사용 / 입력 모니터링 권한이 유지됩니다.

## 다운로드

| 파일 | 설명 |
|---|---|
| `OpenType-0.1.12-arm64.dmg` | 디스크 이미지. 「응용 프로그램」으로 끌어다 놓습니다(macOS 26.0+, arm64) |
| `OpenType-0.1.12-arm64.zip` | 압축 파일. 풀면 `OpenType.app`이 나옵니다(macOS 26.0+, arm64) |

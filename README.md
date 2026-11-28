# 게임 마켓 전환 · Game Market Swap

**[0.5.0 베타 ZIP 다운로드 · 약 38.5 MB](https://github.com/sdsr/GameMarketSwap-Releases/releases/download/v0.5.0-beta/GameMarketSwap-0.5.0-beta.zip)** — 압축을 모두 풀고 **START_HERE.html**을 여세요. 폰에 설치할 파일은 **`dist/GameMarketSwap-0.5.0.apk`**입니다. APK·그림 설명서·라이선스·대응 소스가 함께 들어 있습니다.

[설치·사용 안내](INSTALL.md) · [릴리스](https://github.com/sdsr/GameMarketSwap-Releases/releases/tag/v0.5.0-beta) · [SHA256SUMS 다운로드](https://github.com/sdsr/GameMarketSwap-Releases/releases/download/v0.5.0-beta/SHA256SUMS) · [개인정보 안내](PRIVACY.md)

Android에서 두 공식 스토어 버전이 같은 게임 리소스를 번갈아 사용하도록 도와줍니다. 원신, 붕괴 스타레일, 명조, 블루 아카이브, 명일방주 엔드필드를 선택할 수 있습니다. Android 11 이상이 필요하며 직접 확인한 기기는 S26 Ultra / Android 17입니다.

## 처음 사용하는 순서

1. ZIP 전체를 내려받아 압축을 풀고 `dist/GameMarketSwap-0.5.0.apk`를 설치합니다. 기존 앱이 있으면 **삭제하지 않고 같은 서명의 APK로 업데이트**합니다.
2. Wi-Fi와 무선 디버깅을 켭니다. 앱에서 **처음 페어링**을 누르고 설정의 페어링 코드 창을 켠 채 알림의 **코드 입력**으로 6자리 코드를 보냅니다.
3. 전환 도우미의 **실행 중**을 확인합니다. 이후에는 Wi-Fi 없이 사용할 수 있습니다. 재부팅하거나 도우미가 종료되면 다시 시작해야 합니다.
4. 게임의 두 공식 스토어 버전을 준비하고 앱·게임 데이터·음성·선택 다운로드를 맞춥니다. **보존할 리소스 원본**을 골라 처음 설정합니다.
5. 현재 스토어를 계속 쓰려면 상태 카드의 **실행**, 다른 스토어로 바꾸려면 **전환·실행**을 누릅니다.

초기 설정은 중복 원본을 보관하므로 저장 공간이 바로 줄지 않습니다. **중복 리소스 정리**는 보관본 데이터를 실제로 삭제하며 관리 종료로 되살아나지 않습니다. 원복·앱 삭제·다른 서명 설치 전에는 [설치 안내의 복구 절차](INSTALL.md#복구와-종료)를 확인하세요.

## 배포 자료와 소스

이 저장소는 설치 안내와 릴리스를 제공합니다. 베타 ZIP에는 대응하는 전체 앱 소스 스냅샷과 의존 파일이 포함됩니다. Git 개발 이력, 개인 서명 키, 기기 인증 정보와 실제 게임 데이터는 포함하지 않습니다. 소스와 라이선스가 함께 전달되도록 ZIP 전체를 공유해 주세요.

GitHub가 자동 생성하는 **Source code (zip)**은 이 안내 저장소의 압축본입니다. 설치할 때는 이름이 **GameMarketSwap-0.5.0-beta.zip**인 릴리스 파일을 받으세요.

프로젝트 자체 소스에는 [Apache-2.0](LICENSE)을 적용하며, 타사 라이브러리와 게임·스토어 자산은 각 원래 조건을 유지합니다. 자세한 내용은 [NOTICE](NOTICE)와 ZIP의 라이선스·재빌드 안내에 있습니다.

0.5 실기기 시험에서는 도우미 연결·접근 차단·무선 기능을 끈 상태의 조회·작은 파일 검사를 확인했습니다. USB는 제어·관찰용으로 연결했으며 실제 게임 폴더를 이동하거나 삭제하지 않았습니다. 기기·OS·게임 업데이트별 동작은 다를 수 있습니다. [검증 범위와 파일 지문](VERIFICATION.md)

문제는 [Issues](https://github.com/sdsr/GameMarketSwap-Releases/issues)에 남길 수 있습니다. 계정 ID·이메일·IP 주소·페어링 코드가 보이는 화면은 가리고, 인증 파일은 올리지 마세요.

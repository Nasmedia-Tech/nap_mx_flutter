# nap mx Flutter 상세 연동 가이드

이 문서는 `nap_mx_flutter`를 Android·iOS Flutter 앱에 적용하는 순서를 설명합니다. 플러그인은 Flutter와 nap mx 네이티브 SDK 사이의 공통 API를 제공하지만, 매체 계정 발급, 개인정보 동의 UI, 선택 광고 네트워크의 앱 키와 네이티브 초기화는 호스트 앱의 책임입니다.

웹 문서는 [nap mx Flutter SDK (Beta) 공식 가이드](https://napmx.github.io/#/flutter/)에 있습니다. 네이티브 SDK 요구사항은 [nap mx 공식 가이드](https://napmx.github.io/)를 따릅니다.

이 문서는 플러그인 `v0.1.11` 기준입니다.

| 항목 | 버전 |
|---|---|
| Flutter CI | 3.44.9 |
| Android Core | `admixer-ssp:2.7.0` |
| Android BOM | `admixer-bom:2026.12.01` |
| iOS Mediation | `AdMixerMediation` 2.7.0 (SPM), 2.6.1 (CocoaPods) |
| iOS Core | `AdMixer` 1.6.1 (SPM), 1.5.1 (CocoaPods) |

## 1. 시작 전 준비

nap mx 운영 담당자를 통해 다음 값을 준비합니다.

- 앱당 하나의 Media Key
- 사용할 광고 포맷별 AdUnit ID
- 미디에이션 네트워크를 사용한다면 해당 네트워크의 App ID 또는 Publisher Key
- 운영 지면과 분리된 테스트용 지면

공용 테스트 ID는 없습니다. 테스트 값이 없다고 운영 ID나 다른 앱의 ID를 대신 쓰지 마세요.

플랫폼별 ID 형식도 다릅니다.

| 플랫폼 | Media Key | AdUnit ID |
|---|---|---|
| Android | 문자열 | 문자열 |
| iOS | 숫자로 변환 가능한 문자열 | 숫자로 변환 가능한 문자열 |

Dart API는 두 플랫폼을 함께 지원하기 위해 모두 `String`으로 받습니다. iOS 빌드에서는 예를 들어 `'12345'`는 허용되지만 `'banner-home'`은 초기화 또는 요청 단계에서 거부됩니다.

연동 책임은 다음처럼 구분합니다.

| 항목 | 플러그인 | 매체 앱 |
|---|---|---|
| nap mx Core 초기화 | 담당 | 설정값과 호출 시점 결정 |
| 광고 load/show/해제 | 담당 | 화면 수명주기와 UX 결정 |
| SDK 광고 뷰 표시 | 담당 | 광고 뷰를 그대로 배치 |
| CMP와 동의 UI | 제공하지 않음 | 담당 |
| iOS ATT 요청 | 제공하지 않음 | 담당 |
| 선택 네트워크 설치·App ID | 포함하지 않음 | 담당 |
| iOS 선택 네트워크 초기화 | 제공하지 않음 | 담당 |
| 보상 금액·중복 지급 방지 | transaction ID 전달 | 담당 |

## 2. 플러그인 설치

현재 `pub.dev`에는 배포하지 않습니다. 재현 가능한 빌드를 위해 브랜치가 아니라 태그를 지정합니다.

```yaml
dependencies:
  nap_mx_flutter:
    git:
      url: https://github.com/Nasmedia-Tech/nap_mx_flutter.git
      ref: v0.1.11 # 릴리스 태그를 지정합니다. main은 쓰지 마세요.
```

```bash
flutter pub get
```

## 3. 키를 안전하게 주입하기

Media Key와 AdUnit ID를 Dart 소스, 공개 `.env`, CI 로그에 직접 넣지 않는 구성을 권장합니다. Sample 앱처럼 `--dart-define-from-file`을 사용할 수 있습니다.

```json
{
  "NAP_MX_MEDIA_KEY": "발급받은_MEDIA_KEY",
  "NAP_MX_BANNER_ID": "발급받은_BANNER_ID",
  "NAP_MX_REWARDED_ID": "발급받은_REWARDED_ID"
}
```

```bash
# 이 파일은 반드시 .gitignore에 포함합니다.
flutter run --dart-define-from-file=config/local.json
```

```dart
// 컴파일 시 주입한 값입니다. 값 자체를 로그에 출력하지 마세요.
const mediaKey = String.fromEnvironment('NAP_MX_MEDIA_KEY');
const bannerId = String.fromEnvironment('NAP_MX_BANNER_ID');
const rewardedId = String.fromEnvironment('NAP_MX_REWARDED_ID');
```

`--dart-define`은 소스 커밋을 막기 위한 방법이지 완전한 비밀 저장소는 아닙니다. 앱 바이너리에 포함되는 광고 식별 값은 추출될 수 있으므로 서버 비밀키나 관리 API 토큰을 넣어서는 안 됩니다.

## 4. Android 설정

플러그인은 nap mx Core를 포함합니다. 매체 앱은 사용하는 선택 어댑터만 추가합니다.

### 4.1 선택 어댑터

앱 모듈의 `android/app/build.gradle.kts` 예시입니다.

```kotlin
dependencies {
    // nap mx 모듈 버전을 공식 검증 조합으로 정렬합니다.
    implementation(platform("io.github.nasmedia-tech:admixer-bom:2026.12.01"))

    // 사용하는 네트워크만 남깁니다.
    implementation("io.github.nasmedia-tech:admixer-admanager")       // Google Ad Manager
    // implementation("io.github.nasmedia-tech:admixer-naveradmanager") // Naver Ad Manager
    // implementation("io.github.nasmedia-tech:admixer-adfit")          // Kakao AdFit
    // implementation("io.github.nasmedia-tech:admixer-pangle")         // Pangle
    // implementation("io.github.nasmedia-tech:admixer-applovin")       // AppLovin
    // implementation("io.github.nasmedia-tech:admixer-unity")          // Unity Ads
    // implementation("io.github.nasmedia-tech:admixer-teads")          // Teads

    // beta: classic admixer-admanager와 동시에 넣지 않습니다.
    // implementation("io.github.nasmedia-tech:admixer-gma-nextgen")
}
```

Core만 사용할 때는 위 어댑터 의존성이 필요 없습니다. 모든 어댑터를 편의상 한꺼번에 설치하면 앱 크기, Manifest, 개인정보 선언과 네트워크 초기화 범위가 불필요하게 커집니다.

Google 광고 ID 라이브러리는 Core가 API 21 호환 버전 `play-services-ads-identifier:18.0.0`을 가져옵니다. `18.2.0`은 구형 Android에서 `java.time.Duration` 관련 크래시가 있어 사용하지 마세요. 앱의 `minSdk`가 23 이상이면 Google 수정판 `18.3.0`을 앱 의존성에 추가할 수 있습니다. 최신 AdManager/Naver/GMA NextGen 어댑터는 `18.3.0`을 전이 의존성으로 포함합니다.

```kotlin
// android/app/build.gradle.kts — minSdk 23 이상인 앱에만 추가
dependencies {
    implementation("com.google.android.gms:play-services-ads-identifier:18.3.0")
}
```

다른 플러그인을 함께 쓰는 앱은 `./gradlew :app:dependencyInsight --dependency play-services-ads-identifier --configuration releaseRuntimeClasspath`로 최종 버전을 확인하세요. `18.2.0`으로 해석되면 이를 요구하는 의존성을 업데이트하세요. 업데이트할 수 없는 API 21~22 앱은 해당 아티팩트만 `resolutionStrategy.force("com.google.android.gms:play-services-ads-identifier:18.0.0")`로 고정한 뒤 다시 확인합니다.

`admixer-admanager`를 사용한다면 `play-services-ads`를 25.2.0으로 고정하세요. 공식 Android 가이드는 25.3.0 이상을 비호환으로 명시합니다. Flutter 앱은 다른 광고·분석 플러그인이 같은 아티팩트를 전이 의존으로 끌어오는 경우가 많아, 고정하지 않으면 상위 버전으로 해석될 수 있습니다.

```kotlin
// admixer-admanager를 사용할 때만 적용합니다.
configurations.configureEach {
    resolutionStrategy {
        force("com.google.android.gms:play-services-ads:25.2.0")
    }
}
```

실제로 어떤 버전이 선택됐는지 확인하세요.

```bash
cd android
# 뒤에 콜론을 붙여야 play-services-ads-identifier 가 함께 걸리지 않습니다.
./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep "play-services-ads:"
```

GMA NextGen을 선택했다면 classic Google Mobile Ads SDK가 함께 해석되지 않도록 공식 가이드의 전역 exclude가 추가로 필요합니다.

```kotlin
// admixer-gma-nextgen을 사용할 때만 적용합니다.
configurations.configureEach {
    exclude(group = "com.google.android.gms", module = "play-services-ads")
}
```

NextGen은 `admixer-admanager`와 함께 사용할 수 없으며 최소 API 24가 필요합니다. 도입 전 nap mx 운영 담당자와 지원 범위를 확인하세요.

### 4.2 추가 Maven 저장소

AdFit, Pangle, Teads를 사용할 때만 앱의 `android/build.gradle.kts`에 있는 `allprojects` 블록에 필요한 저장소를 추가합니다. 기본 Flutter 템플릿은 이 블록에서 저장소를 선언하므로, `settings.gradle.kts`의 `dependencyResolutionManagement`에 추가한 저장소는 사용되지 않아 의존성을 찾지 못합니다.

```kotlin
// android/build.gradle.kts
allprojects {
    repositories {
        google()
        mavenCentral()

        // Kakao AdFit 사용 시
        maven("https://devrepo.kakao.com/nexus/content/groups/public/")

        // Pangle 사용 시
        maven("https://artifact.bytedance.com/repository/pangle/")

        // Teads 사용 시: 공식 가이드의 저장소를 모두 유지합니다.
        maven("https://sdk.teads.tv/android/repo")
        maven("https://teads.jfrog.io/artifactory/SDKAndroid-maven-prod")
        maven("https://developer.huawei.com/repo/")
    }
}
```

사용하지 않는 네트워크의 저장소는 추가하지 않아도 됩니다.

### 4.3 AndroidManifest

네트워크가 요구하는 값만 `<application>` 안에 추가합니다. 예를 들어 Google Ad Manager를 사용하는 경우:

```xml
<application ...>
    <!-- nap mx 운영 담당자로부터 전달받은 Google App ID를 사용합니다. -->
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-################~##########" />
</application>
```

Naver Ad Manager의 `com.naver.gfpsdk.PUBLISHER_CD`는 공식 어댑터에서 관리하므로 매체 앱 Manifest에 중복 선언하지 않습니다. 다른 네트워크 설정과 권한은 해당 네트워크의 최신 공식 문서를 함께 확인하세요.

### 4.4 Android 최소 요구사항

| 구성 | 최소 API |
|---|---:|
| Core, AdFit, Pangle, Unity, Teads | 21 |
| Google Ad Manager, Naver Ad Manager | 23 |
| AppLovin, GMA NextGen | 24 |

플러그인은 Java 17로 빌드되며 호스트의 AGP·Kotlin 버전을 사용합니다. Android 기준은 AGP 8.10.1 이상(compile SDK 36), Kotlin 2.1.0 이상이며 Kotlin 2.2.10을 권장합니다. SDK 2.5.0은 `kotlin-stdlib:2.2.10`에 의존하므로 stdlib를 호스트 컴파일러 버전으로 강제 낮추지 마세요. 선택 어댑터를 추가하면 해당 어댑터의 Kotlin·AGP 요구사항도 확인해야 합니다.

AGP 8 호스트의 `android/settings.gradle.kts`에는 다음처럼 Kotlin 플러그인 버전을 선언합니다(AGP 선언과 Flutter 플러그인 로더 등 기존 설정은 유지).

```kotlin
plugins {
    id("org.jetbrains.kotlin.android") version "2.2.10" apply false
}
```

앱의 `android/app/build.gradle.kts`에서는 Android 플러그인 다음, Flutter 플러그인 전에 `id("org.jetbrains.kotlin.android")`를 적용합니다. nap_mx_flutter 모듈에는 호스트의 Kotlin 플러그인을 자동 적용하므로 로컬 복사본 수정이 필요하지 않습니다.

AGP 9에서 `android.builtInKotlin=false`인 경우에도 위 설정이 필요합니다. Flutter 3.44에서는 `android.newDsl=false`도 유지하세요. 내장 Kotlin을 활성화한 AGP 9 호스트에는 Kotlin Android 플러그인을 추가하지 않으며, Flutter 앱의 내장 Kotlin 연동은 Flutter 3.47 이상에서 사용하세요.

빌드 검증 조합:

| AGP / Gradle | Kotlin | 검증 범위 |
|---|---|---|
| 8.10.1 / 8.11.1 | 2.1.0, 2.2.10 | Flutter 3.44.9 예제 debug/release APK(R8 포함), Android 단위 테스트 |
| 9.0.1 / 9.1.0 | 내장 Kotlin(2.2.10) | 독립 Android 호스트의 플러그인 debug/release AAR, Android 단위 테스트 |
| 9.0.1 / 9.1.0 | 외부 KGP 2.3.20, 내장 Kotlin·새 DSL 비활성화 | 독립 Android 호스트의 플러그인 debug/release AAR, Android 단위 테스트 |

AGP 9 조합은 Flutter 앱이 아닌 별도 Android 프로젝트에서 플러그인을 빌드해 확인했습니다.

### 4.5 Google SDK 입찰 광고 소스

`admixer-admanager`를 사용한다면 Google SDK 입찰 광고 소스 어댑터도 추가하세요. 어댑터가 있어야 해당 광고 소스가 입찰에 참여합니다. 대상 광고 소스는 [Android 시작 가이드](https://napmx.github.io/#/android/native/getting-started)의 "Google SDK 입찰 광고 소스 설정"과 같습니다. 입찰 어댑터는 Google Mobile Ads SDK 안에서 동작하므로 Dart 코드나 `NapMxConfiguration` 설정은 필요 없고, 호스트 앱의 Gradle 의존성만 추가합니다.

4.1에서 `play-services-ads`를 25.2.0으로 고정했으므로 어댑터도 **25.2.0 이하를 요구하는 버전**으로 명시해야 합니다. 버전 없이 최신 어댑터를 추가하면 어댑터는 25.3.0 이상을 기대하는데 `force`가 25.2.0으로 낮춰, 빌드는 성공해도 런타임에 어댑터 초기화나 입찰이 실패할 수 있습니다.

```kotlin
// android/app/build.gradle.kts
dependencies {
    implementation(platform("io.github.nasmedia-tech:admixer-bom:2026.12.01"))
    implementation("io.github.nasmedia-tech:admixer-admanager")

    // Google SDK 입찰 광고 소스 — play-services-ads 25.2.0 호환 버전
    implementation("com.google.ads.mediation:pangle:8.0.0.5.0")
    implementation("com.google.ads.mediation:applovin:13.6.2.0")
    implementation("com.google.ads.mediation:fyber:8.4.5.0")      // DT Exchange
    implementation("com.google.ads.mediation:inmobi:11.3.0.0")
    implementation("com.google.ads.mediation:vungle:7.7.4.1")     // Liftoff Monetize
    implementation("com.google.ads.mediation:facebook:6.21.0.3")  // Meta Audience Network
    implementation("com.google.ads.mediation:moloco:4.8.1.0")
    implementation("com.unity3d.ads:unity-ads:4.18.0")            // Unity Ads SDK — 어댑터에 포함되지 않아 함께 추가
    implementation("com.google.ads.mediation:unity:4.18.0.0")
    implementation("com.google.ads.mediation:mintegral:17.1.61.0")
}
```

Unity Ads 어댑터는 다른 어댑터와 달리 Unity Ads SDK(`unity-ads`)를 의존성으로 끌어오지 않습니다. `admixer-unity`를 쓰지 않는다면 반드시 `unity-ads`를 직접 추가하세요. 빠뜨리면 빌드는 성공하지만 런타임에 Unity 입찰 어댑터가 초기화되지 않습니다.

| 광고 소스 | 어댑터 버전 | 요구 `play-services-ads` | nap mx 어댑터와 함께 사용할 때 |
|---|---|---|---|
| Pangle | `pangle:8.0.0.5.0` | 25.2.0 | `admixer-pangle`과 같은 `pag-sdk` 8.0.0.5 |
| AppLovin | `applovin:13.6.2.0` | 25.1.0 | `admixer-applovin`의 `applovin-sdk` 13.6.3으로 해석 |
| DT Exchange | `fyber:8.4.5.0` | 25.2.0 | - |
| InMobi | `inmobi:11.3.0.0` | 25.2.0 | - |
| Liftoff Monetize | `vungle:7.7.4.1` | 25.2.0 | - |
| Meta Audience Network | `facebook:6.21.0.3` | 25.2.0 | - |
| Moloco | `moloco:4.8.1.0` | 25.2.0 | - |
| Unity Ads | `unity:4.18.0.0` + `unity-ads:4.18.0` | 25.2.0 | `admixer-unity`의 `unity-ads` 4.18.1로 해석 |
| Mintegral | `mintegral:17.1.61.0` | 25.2.0 | - |

위 버전은 2026-10-12 Google Maven 기준으로, 각 광고 소스에서 `play-services-ads` 25.2.0 이하를 요구하는 가장 최신 버전입니다. 같은 광고 소스의 다음 버전부터는 25.3.0 이상을 요구합니다. nap mx가 `play-services-ads` 상한을 올리면 이 표도 함께 갱신합니다. AppLovin·Unity Ads는 nap mx 어댑터와 함께 쓰면 SDK가 패치 버전 하나 높게 해석되므로, 실기기 확인 결과를 nap mx 운영 담당자와 공유하세요.

Pangle과 Mintegral은 별도 Maven 저장소가 필요합니다. Pangle 저장소는 `admixer-pangle`을 쓰지 않아도 입찰 광고 소스만으로 필요합니다. 4.2와 같이 `android/build.gradle.kts`의 `allprojects` 블록에 추가합니다.

```kotlin
// android/build.gradle.kts
allprojects {
    repositories {
        google()
        mavenCentral()
        maven("https://artifact.bytedance.com/repository/pangle/")                         // Pangle
        maven("https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea") // Mintegral
    }
}
```

Android 네이티브 가이드와 마찬가지로 입찰 어댑터를 위한 별도 초기화 코드는 추가하지 않습니다. 적용 후 4.1의 `dependencies` 명령으로 `play-services-ads`가 25.2.0으로 해석되는지 다시 확인하고, 5.6의 Debug Options Menu로 어댑터 상태를 확인합니다.

## 5. iOS 설정

플러그인의 Swift Package는 필수 Mediation 2.7.0과 Core 1.6.1을 함께 가져옵니다. 선택 네트워크 SDK는 매체 앱에서 추가합니다.

### 5.1 Swift Package Manager

Flutter SPM을 사용하는 앱은 다음 명령으로 활성화할 수 있습니다.

```bash
flutter config --enable-swift-package-manager
```

선택 네트워크를 사용하는 경우 Xcode의 **Package Dependencies**에서 해당 패키지만 앱 타깃에 연결합니다.

| 네트워크 | Package URL |
|---|---|
| Google Ad Manager | `https://github.com/Nasmedia-Tech/iOS-SSP-GAM-SPM.git` |
| Naver Ad Manager | `https://github.com/Nasmedia-Tech/iOS-SSP-NAM-SPM.git` |
| Kakao AdFit | `https://github.com/Nasmedia-Tech/iOS-SSP-AdFit-SPM.git` |
| Pangle | `https://github.com/Nasmedia-Tech/iOS-SSP-Pangle-SPM.git` |
| AppLovin | `https://github.com/Nasmedia-Tech/iOS-SSP-AppLovin-SPM.git` |
| Unity Ads | `https://github.com/Nasmedia-Tech/iOS-SSP-UnityAds-SPM.git` |
| Teads | `https://github.com/Nasmedia-Tech/iOS-SSP-Teads-SPM.git` |

SPM과 CocoaPods로 같은 네트워크 SDK를 중복 연결하지 마세요.

### 5.2 CocoaPods를 사용하는 호스트 앱

iOS SDK는 Mediation 2.7.0부터 SPM으로만 제공됩니다. CocoaPods에서는 플러그인이 마지막 CocoaPods 버전인 Mediation 2.6.1과 그에 맞춘 Core 1.5.1을 고정하므로, 최신 iOS SDK를 쓰려면 5.1의 SPM으로 전환하세요.

> **CocoaPods 지원은 플러그인 0.2.0에서 제거할 예정입니다.** 그 전에 5.1의 SPM으로 전환하고, `Podfile`에 넣어 둔 nap mx 어댑터 Pod도 같은 네트워크의 SPM 패키지로 바꿔 주세요. SPM 패키지는 Pod보다 높은 버전을 요구할 수 있습니다(AdFit은 iOS 15, Naver Ad Manager는 NAMSDK 8.20.0 이상). 전환 순서는 [공식 iOS 가이드](https://napmx.github.io/#/ios/native/getting-started)의 "SPM으로 전환하기"를 따르세요.

프로젝트가 CocoaPods 기반이면 사용하는 어댑터만 `Podfile`에 추가합니다.

```ruby
target 'Runner' do
  use_frameworks!

  # 플러그인의 필수 SDK는 podspec 의존성으로 설치됩니다.
  pod 'AdMixerMediationGAM'       # Google을 사용할 때만
  # pod 'AdMixerMediationNAM'     # Naver를 사용할 때만
  # pod 'AdMixerMediationPangle'  # Pangle을 사용할 때만
end
```

```bash
cd ios
pod install --repo-update
```

### 5.3 Info.plist, ATT, SKAdNetwork

ATT 요청은 플러그인이 자동으로 띄우지 않습니다. 추적 권한을 요청하는 앱만 사용자에게 보여 줄 문구를 작성합니다.

```xml
<!-- ATT를 요청하는 앱에만 추가합니다. -->
<key>NSUserTrackingUsageDescription</key>
<string>맞춤형 광고 제공을 위해 기기 식별자 사용 권한이 필요합니다.</string>

<!-- Google Ad Manager 사용 시 발급받은 앱 ID로 교체합니다. -->
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-################~##########</string>
```

ATT를 사용한다면 앱이 active가 된 뒤 한 번만 요청합니다. 플러그인은 이 코드를 대신 실행하지 않습니다.

```swift
import AppTrackingTransparency

func sceneDidBecomeActive(_ scene: UIScene) {
    guard #available(iOS 14, *),
          ATTrackingManager.trackingAuthorizationStatus == .notDetermined else {
        return
    }

    ATTrackingManager.requestTrackingAuthorization { status in
        // status를 앱의 개인정보 정책과 CMP 흐름에 반영합니다.
    }
}
```

SKAdNetwork 목록은 선택한 네트워크와 버전에 따라 바뀌므로 이 문서에는 싣지 않습니다. 배포 전에 [공식 iOS 설정 가이드](https://napmx.github.io/#/ios/native/getting-started)의 최신 목록을 앱 `Info.plist`와 대조하세요.

플러그인과 Core에는 Privacy Manifest가 들어 있지만, 앱이 수집하는 데이터와 선택 네트워크 SDK의 항목은 앱에서 작성해야 합니다. 배포 전에 Xcode Privacy Report를 확인하세요.

### 5.4 네트워크별 네이티브 초기화

iOS의 Google, Pangle, AppLovin, Unity, Naver 등은 각 SDK 초기화가 필요할 수 있습니다. 다음 순서를 지킵니다.

1. 앱의 CMP 또는 저장된 사용자 선택을 읽습니다.
2. 필요한 개인정보 신호를 확정합니다.
3. 네트워크 SDK가 초기화 시점에 읽는 동의 신호를 먼저 설정합니다.
4. `AppDelegate` 또는 활성 `SceneDelegate`에서 선택 네트워크 SDK를 초기화합니다.
5. Flutter에서 `NapMx.initialize`를 호출합니다.

네트워크 SDK를 Flutter 실행 전에 초기화한다면, 해당 네트워크가 초기화 시 읽는 동의 값도 Swift에서 먼저 설정해야 합니다. Dart의 `NapMxPrivacySettings`는 그보다 나중에 전달되므로, 이미 초기화된 네트워크에는 적용되지 않습니다. nap mx Core에 전달하는 기본 형태는 다음과 같습니다.

```swift
import AdMixerMediation

// AppDelegate.didFinishLaunchingWithOptions 안에서,
// CMP/저장된 사용자 선택을 읽은 뒤 네트워크 초기화보다 먼저 실행합니다.
let consent = AMMConsent()
consent.gdprConsent = .granted       // 예시 값입니다. CMP 결과를 넣으세요.
consent.usSaleConsent = .denied      // denied = 판매/공유 옵트아웃
consent.childDirected = .denied      // granted = 아동 대상
consent.underAgeOfConsent = .denied  // granted = 동의 연령 미만
AMMediation.shared.setConsent(consent)

// 그 다음 설치한 네트워크 SDK만 각 공식 가이드에 따라 초기화합니다.
// GoogleMobileAds, Pangle, AppLovin, Unity, Naver 등을 사용하지 않으면
// 해당 SDK import와 초기화 코드도 넣지 않습니다.
```

CMP 결과가 없을 때 `.granted`로 채우지 마세요. Naver Ad Manager는 공식 가이드에 따라 setup 후 같은 consent를 다시 설정해야 할 수 있습니다.

이 플러그인의 `mediation` 맵은 iOS 네트워크 초기화를 대신하지 않습니다. iOS에서 비어 있지 않은 `mediation`을 전달하면 `mediation_configuration_unsupported` 오류를 반환합니다.

### 5.5 Google SDK 입찰 광고 소스

`AdMixerMediationGAM`을 사용한다면 Google SDK 입찰 광고 소스 어댑터도 추가하세요. 어댑터가 있어야 해당 광고 소스가 입찰에 참여합니다. 대상 광고 소스, SPM Repository URL과 고정 버전은 [iOS 시작 가이드](https://napmx.github.io/#/ios/native/getting-started)의 "1-3. Google 네트워크 - SDK 입찰 광고 소스 설정"과 같습니다. Dart 코드나 `NapMxConfiguration` 설정은 필요 없고, 호스트 앱의 `ios/` 프로젝트에만 추가합니다. 5.1·5.2에서 고른 방식 하나로만 추가하고, SPM과 CocoaPods에 같은 어댑터를 중복 연결하지 마세요.

CocoaPods 프로젝트는 `ios/Podfile`의 `Runner` 타깃에 추가합니다.

```ruby
target 'Runner' do
  use_frameworks!

  pod 'AdMixerMediationGAM'

  # Google SDK 입찰 광고 소스
  pod 'GoogleMobileAdsMediationPangle'     # nap mx Pangle 사용 시 '7.9.0.6.0'으로 고정
  pod 'GoogleMobileAdsMediationAppLovin'   # nap mx AppLovin 사용 시 '13.5.1.0'으로 고정
  pod 'GoogleMobileAdsMediationFacebook'   # Meta
  pod 'GoogleMobileAdsMediationVungle'     # Liftoff Monetize
  pod 'GoogleMobileAdsMediationMintegral'
  pod 'GoogleMobileAdsMediationFyber'      # DT Exchange
  pod 'GoogleMobileAdsMediationInMobi'
  pod 'GoogleMobileAdsMediationMoloco'
  pod 'GoogleMobileAdsMediationUnity'      # nap mx Unity Ads 사용 시 추가하지 않음
end
```

```bash
cd ios
pod install --repo-update
```

SPM 프로젝트는 `ios/Runner.xcworkspace`를 열고 **File > Add Package Dependencies**에서 iOS 시작 가이드 표의 Repository URL을 `Runner` 타깃에 추가합니다. Dependency Rule은 **Up to Next Major Version**을 사용하되, 아래 고정 대상은 해당 버전으로 지정합니다.

| 조건 | 입찰 어댑터 | CocoaPods | SPM |
|---|---|---|---|
| nap mx Pangle(`AdMixerMediationPangle`)도 사용 | Pangle | `7.9.0.6.0` | `7.9.600` |
| nap mx AppLovin(`AdMixerMediationAppLovin`)도 사용 | AppLovin | `13.5.1.0` | `13.5.100` |
| nap mx Unity Ads(`AdMixerMediationUnityAds`)도 사용 | Unity Ads | 추가하지 않음 | 추가하지 않음 |

고정이 필요한 이유는 nap mx 어댑터가 Pangle `Ads-Global`을 7.4.0.8 이상 8.2.2 미만, `AppLovinSDK`를 13.3.1 이상 13.5.2 미만으로 제한하기 때문입니다. 최신 입찰 어댑터는 이 범위를 벗어난 네트워크 SDK를 요구해 `pod install` 또는 패키지 해석이 실패합니다. 해석이 실패하면 어댑터 버전을 임의로 올리거나 nap mx 어댑터를 빼지 말고 nap mx 운영 담당자에게 문의하세요.

iOS는 네이티브 가이드와 같이 앱이 Google Mobile Ads SDK를 직접 시작해야 입찰 어댑터도 함께 초기화됩니다. 5.4의 순서대로 동의 설정 뒤, Flutter의 `NapMx.initialize`보다 먼저 호출합니다.

```swift
// ios/Runner/AppDelegate.swift
import Flutter
import GoogleMobileAds
import UIKit

@main
@objc class AppDelegate: FlutterAppDelegate, FlutterImplicitEngineDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    // 5.4의 AMMediation.shared.setConsent(consent)를 사용한다면 이 줄보다 먼저 호출합니다.
    MobileAds.shared.start()
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }

  func didInitializeImplicitFlutterEngine(_ engineBridge: FlutterImplicitEngineBridge) {
    GeneratedPluginRegistrant.register(with: engineBridge.pluginRegistry)
  }
}
```

### 5.6 Google 입찰 어댑터 작동 확인

입찰 광고 소스를 추가한 뒤에는 Google Mobile Ads SDK의 Debug Options Menu로 입찰 광고 소스와 어댑터 상태를 확인합니다. 플러그인은 이 메뉴를 여는 Dart API를 제공하지 않으므로, 테스트 빌드에서 호스트 앱이 MethodChannel 등으로 네이티브 API를 직접 호출합니다.

- Android: `MobileAds.openDebugMenu(activity, adUnitId)` — [Google 공식 가이드](https://developers.google.com/ad-manager/mobile-ads-sdk/android/debug?hl=ko)
- iOS: `DebugOptionsViewController(adUnitID:)` — [Google 공식 가이드](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/debug?hl=ko)

메뉴에 사용할 광고 단위 ID는 nap mx 운영 담당자에게 전달받은 값을 사용하세요. 확인 절차는 네이티브와 같습니다.

1. Debug Options Menu를 열 수 있는 테스트 앱을 빌드합니다.
2. 테스트 앱을 nap mx 운영 담당자에게 전달합니다.
3. 운영 담당자가 테스트 기기에서 메뉴를 열고 광고를 요청해 입찰 광고 소스와 어댑터 상태를 확인합니다. 어댑터별 초기화 상태와 SDK 버전은 메뉴에서 **Open ad inspector**를 선택한 뒤 **Adapters** 탭에서 확인합니다. ad inspector는 테스트 기기로 등록된 기기에서만 열립니다. ([Android](https://developers.google.com/ad-manager/mobile-ads-sdk/android/ad-inspector/launch-ad-inspector), [iOS](https://developers.google.com/ad-manager/mobile-ads-sdk/ios/ad-inspector/launch-ad-inspector))

운영 빌드에서는 디버그 메뉴 진입점을 노출하지 마세요.

## 6. 개인정보 신호와 SDK 초기화

초기화는 앱 프로세스에서 한 번만 수행합니다. 광고 화면마다 다시 초기화하지 마세요. 앱 시작 직후 무조건 호출하기보다 CMP/연령 설정 등 필요한 개인정보 판단이 끝난 시점에 호출합니다.

```dart
import 'package:nap_mx_flutter/nap_mx_flutter.dart';

Future<void> initializeAds() async {
  // 1) CMP 결과가 없으면 임의로 granted를 넣지 않습니다.
  // unspecified는 값을 전달하지 않는다는 뜻이며, 동의로 처리되지 않습니다.
  const privacy = NapMxPrivacySettings(
    gdprConsent: NapMxConsentStatus.unspecified,
    usSaleConsent: NapMxConsentStatus.unspecified,
    childDirected: NapMxConsentStatus.unspecified,

    // iOS SDK는 지원하지만 Android Core에는 대응 setter가 없습니다.
    // 두 플랫폼 공용 구성에서는 unspecified를 유지하고,
    // Android 선택 네트워크에 필요한 설정은 호스트 앱에서 처리합니다.
    underAgeOfConsent: NapMxConsentStatus.unspecified,
  );

  await NapMx.initialize(
    NapMxConfiguration(
      mediaKey: mediaKey,

      // 사용할 모든 지면 ID를 목록으로 등록합니다(같은 포맷의 여러 지면 포함).
      // 요청할 때도 controller와 NapMxAdView에 ID를 명시해야 합니다.
      additionalAdUnitIds: const [bannerId, rewardedId],
      privacy: privacy,
      logLevel: NapMxLogLevel.error,

      // Android 공식 SDK의 테스트 모드입니다.
      // iOS에는 같은 API가 없어 true로 설정하면 초기화가 실패합니다.
      // testDeviceIds, usPrivacyString도 Android 전용이라 iOS에서 값을 넣으면 실패합니다.
      // 공용 코드는 false로 두고 발급받은 테스트 지면을 사용하세요.
      testMode: false,
    ),
  );
}
```

동시에 같은 설정으로 `NapMx.initialize`를 여러 번 호출하면 하나의 초기화 작업을 공유합니다. 이미 다른 설정으로 초기화된 뒤 재호출하면 `StateError`가 발생합니다. 계정 전환처럼 설정을 바꿔야 한다면 앱을 다시 시작해야 합니다.

### 6.1 같은 포맷의 여러 지면 등록

`adUnitIds`는 기존 `Map<NapMxAdFormat, String>` 타입을 유지합니다. 같은 포맷의 지면이 여러 개라면 `additionalAdUnitIds: List<String>`에 추가 ID를 등록하세요. 두 컬렉션을 합쳐 공백을 제거하고 중복 ID를 제거한 뒤 Android와 iOS 네이티브 SDK 초기화에 전달합니다. iOS에서는 추가 ID도 정수 문자열이어야 합니다.

권장 방식은 사용할 모든 지면을 `additionalAdUnitIds` 목록으로 등록하고 `adUnitIds`는 생략하는 것입니다.

```dart
await NapMx.initialize(NapMxConfiguration(
  mediaKey: '123', // 실제 발급값으로 교체
  additionalAdUnitIds: ['789', '790'], // 리워드 지면 A, B의 예시 ID
));

final placementB = NapMxFullscreenAdController(
  format: NapMxAdFormat.rewarded,
  adUnitId: '790',
);
await placementB.load();
// 화면 수명에 맞춰 placementB.dispose()를 호출하세요.
```

컨트롤러와 `NapMxAdView`에는 사용할 지면 ID를 명시해야 합니다. `adUnitIdFor(format)`은 기존 맵의 값만 조회하며 추가 목록에서 ID를 선택하지 않습니다. 두 컬렉션이 모두 비었거나 빈 ID가 포함되면 `ArgumentError`가 발생합니다.

추가 목록의 순서와 중복은 Dart의 동일 설정 판정에 영향을 주지 않습니다. 초기화 이후 목록을 변경해 재호출하는 방식으로 ID를 추가할 수는 없으므로 사용할 지면을 처음에 모두 등록하세요. 등록하지 않은 ID로 요청하면 SDK에 그대로 전달되지만, 정상 동작은 보장하지 않습니다.

초기화에 실패하면 광고 영역을 숨기고, 앱의 나머지 기능은 그대로 동작하게 합니다.

```dart
try {
  await initializeAds();
} on NapMxError catch (error) {
  // 키 자체는 로그에 남기지 않습니다.
  debugPrint('nap mx init failed: ${error.code} / ${error.message}');
  // 광고 없이 앱의 나머지 기능은 계속 동작하게 합니다.
}
```

## 7. SDK 및 전체 이벤트 확인

`NapMx.events`는 모든 요청의 이벤트가 합쳐진 전역 스트림입니다. 분석 로그나 공통 모니터링에 사용하고, 개별 화면 로직은 controller의 필터링된 `events`를 사용하세요.

```dart
late final StreamSubscription<NapMxEvent> _allAdEvents;

void startAdMonitoring() {
  _allAdEvents = NapMx.events.listen((event) {
    // network는 SDK가 응답 네트워크를 알려 준 경우에만 값이 있습니다.
    debugPrint(
      'type=${event.type.name}, '
      'format=${event.format?.name}, '
      'network=${event.network ?? "not-reported"}, '
      'elapsedMs=${event.elapsedMilliseconds}',
    );
  });
}

Future<void> stopAdMonitoring() => _allAdEvents.cancel();
```

SDK 버전은 다음처럼 확인합니다.

```dart
final info = await NapMx.getSdkInfo();
debugPrint('plugin=${info.pluginVersion}, sdk=${info.sdkVersion ?? "unknown"}');
// 플랫폼 SDK가 어댑터 버전을 제공하지 않으면 adapterVersions는 null입니다.
```

## 8. 배너·네이티브·인라인 동영상

세 포맷은 SDK의 광고 뷰를 Flutter `PlatformView`로 그대로 표시합니다. 네이티브 광고의 제목·이미지를 꺼내 Flutter 위젯으로 다시 만들면 SDK가 노출과 클릭을 집계하지 못하므로, SDK 템플릿을 그대로 사용하세요.

아래 위젯은 생성, 로드, 취소, 해제를 모두 포함한 예입니다.

```dart
import 'dart:async';

import 'package:flutter/material.dart';
import 'package:nap_mx_flutter/nap_mx_flutter.dart';

class BannerSlot extends StatefulWidget {
  const BannerSlot({required this.adUnitId, super.key});

  final String adUnitId;

  @override
  State<BannerSlot> createState() => _BannerSlotState();
}

class _BannerSlotState extends State<BannerSlot> {
  NapMxAdViewController? _controller;
  StreamSubscription<NapMxEvent>? _events;
  String _status = 'waiting';

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        NapMxAdView(
          format: NapMxAdFormat.banner,
          adUnitId: widget.adUnitId,

          // 배너 기본 높이는 50입니다. 광고 슬롯 크기 안에 배치합니다.
          // 무한 높이 ListView 안에서는 SizedBox/ConstrainedBox를 함께 사용하세요.
          height: 50,
          autoLoad: false,
          onViewCreated: (controller) async {
            _controller = controller;
            _events = controller.events.listen((event) {
              if (!mounted) return;
              setState(() => _status = event.type.name);
            });

            try {
              // PlatformView가 생성된 뒤 한 번만 호출합니다.
              await controller.load();
            } catch (error) {
              if (mounted) setState(() => _status = 'failed: $error');
            }
          },
        ),
        Text(_status),
      ],
    );
  }

  @override
  void dispose() {
    // State.dispose는 async가 아니므로 기다리지 않고 정리를 시작합니다.
    // dispose 이후 도착하는 콜백은 무시됩니다.
    unawaited(_events?.cancel());
    unawaited(_controller?.dispose());
    super.dispose();
  }
}
```

`NapMxAdFormat.native`의 기본 높이는 360, `inlineVideo`는 180입니다. `height`를 바꿀 수 있지만 네이티브 템플릿의 CTA, 광고 표기, 미디어 영역이 잘리지 않는지 작은 화면과 글자 확대 환경에서 확인하세요.

로드 중 화면이 사라지지만 View 자체는 재사용할 예정이면 `cancel()`을 호출할 수 있습니다. 다시 사용하지 않을 때는 반드시 `dispose()`를 호출합니다. dispose된 controller는 재사용할 수 없습니다.

## 9. 전면·전면 동영상

전면 포맷은 controller 하나가 요청 하나를 소유합니다. `load → show → dispose` 순서를 지킵니다.

```dart
import 'dart:async';

import 'package:flutter/foundation.dart';
import 'package:nap_mx_flutter/nap_mx_flutter.dart';

class InterstitialOwner {
  NapMxFullscreenAdController? _ad;
  StreamSubscription<NapMxEvent>? _events;

  Future<void> load(String adUnitId) async {
    // 이전 요청이 남아 있으면 먼저 해제합니다.
    await dispose();

    final ad = NapMxFullscreenAdController(
      format: NapMxAdFormat.interstitial,
      adUnitId: adUnitId,
      loadTimeout: const Duration(seconds: 30),
    );
    _ad = ad;

    // 이 스트림에는 이 controller의 requestId에 해당하는 이벤트만 들어옵니다.
    _events = ad.events.listen((event) {
      if (event.type == NapMxEventType.loadFailed) {
        debugPrint('load failed: ${event.error?.code}');
      }
    });

    // 네이티브 SDK가 로드 성공 또는 실패를 반환할 때 완료됩니다.
    await ad.load();
  }

  Future<void> show() async {
    final ad = _ad;
    if (ad == null || ad.state != NapMxAdState.loaded) {
      throw StateError('광고가 로드되지 않았습니다.');
    }

    // 사용자 액션 직후, 현재 화면이 활성 상태일 때 호출합니다.
    await ad.show();
  }

  Future<void> dispose() async {
    await _events?.cancel();
    _events = null;
    await _ad?.dispose();
    _ad = null;
  }
}
```

전면 동영상은 `NapMxAdFormat.interstitialVideo`만 바꾸면 같은 수명주기를 사용합니다. 앱이 백그라운드이거나 Android Activity/iOS ViewController가 아직 활성화되지 않은 시점에는 `show()`하지 마세요.

## 10. 리워드 광고와 중복 지급 방지

보상은 `NapMxEventType.rewarded` 이벤트를 받았을 때만 지급합니다. `show()` 성공, 동영상 완료, 광고 닫힘은 보상 근거가 아닙니다.

```dart
import 'dart:async';

import 'package:nap_mx_flutter/nap_mx_flutter.dart';

final rewarded = NapMxFullscreenAdController(
  format: NapMxAdFormat.rewarded,
  adUnitId: rewardedId,
);

// show() Future는 광고가 닫힐 때가 아니라 "표시 성공" 콜백에서 완료됩니다.
// 또한 보상과 닫힘의 도착 순서는 네이티브 SDK가 보장하지 않으므로,
// closed를 받자마자 dispose하면 뒤늦게 오는 보상을 놓칠 수 있습니다.
final finished = Completer<void>();
final subscription = rewarded.events.listen((event) {
  if (event.type == NapMxEventType.rewarded && event.reward != null) {
    final transactionId = event.reward!.transactionId;
    if (transactionId.isNotEmpty) {
      // 서버 또는 영속 저장소에서 transactionId의 유일성을 보장합니다.
      // 메모리 Set만으로는 앱 재시작/다중 기기 중복을 막을 수 없습니다.
      unawaited(rewardRepository.grantOnce(transactionId));
    }
    // 보상을 받았으면 바로 정리합니다.
    if (!finished.isCompleted) finished.complete();
  }

  // 표시 자체가 실패하면 보상도 닫힘도 오지 않습니다.
  if (event.type == NapMxEventType.showFailed && !finished.isCompleted) {
    finished.complete();
  }

  // 닫힘이 먼저 왔다면 보상이 뒤따를 수 있으므로 짧게 기다렸다가 정리합니다.
  if (event.type == NapMxEventType.closed && !finished.isCompleted) {
    Future<void>.delayed(const Duration(seconds: 2), () {
      if (!finished.isCompleted) finished.complete();
    });
  }
});

try {
  await rewarded.load();
  await rewarded.show();
  await finished.future;
} finally {
  await subscription.cancel();
  await rewarded.dispose();
}
```

보상 조건을 채우지 못한 사용자는 닫힘만 받습니다. 이때는 위 유예 시간이 지난 뒤 정리되며 지급은 일어나지 않습니다. 지급 누락을 완전히 막아야 한다면 S2S Reward Callback을 함께 사용하고 `transaction_id`를 최종 기준으로 삼으세요.

보상 수량과 종류는 플러그인이 만들지 않습니다. 매체의 상품 정책과 서버 검증 결과를 기준으로 지급하세요. transaction ID가 빈 값으로 올 때의 처리 방식도 서버 담당자와 정해 두세요.

## 11. 이벤트 의미

| 이벤트 | 의미 | 일반적인 앱 처리 |
|---|---|---|
| `initializationSucceeded` | 네이티브 초기화 완료 | 광고 UI 활성화 |
| `loadStarted` | 요청 시작 | 로딩 상태 표시 |
| `loaded` | 표시 가능한 광고 로드 | 전면 광고 Show 버튼 활성화 |
| `loadFailed` | 로드 실패 | 오류 기록 후 UI 복구 |
| `shown` | SDK 표시 콜백 수신. 배너·네이티브는 광고 영역이 50% 이상 보일 때 전달되며, 그보다 먼저 네트워크의 노출 콜백이 오면 그 시점에 전달됨(네트워크 콜백은 광고가 숨겨진 상태에서도 올 수 있음). nap mx 인라인 동영상은 실제 재생이 시작될 때 전달됨 | 노출 상태 기록 |
| `showFailed` | 표시 실패(인라인 뷰 포함). 전면 광고가 화면에 뜨기 전 실패하면 플러그인이 광고를 바로 해제함 | controller 해제 후 필요할 때 새 요청 |
| `clicked` | SDK 클릭 콜백 수신 | 클릭 기록 |
| `completed` | 동영상 완료 콜백 | 보상 지급 근거로 사용하지 않음 |
| `skipped` | 동영상 건너뜀 | UI 상태 복구 |
| `rewarded` | SDK 보상 콜백 | transaction ID 기준 1회 지급 |
| `closed` | 전면 화면 닫힘 | 원래 화면 상태 복구 |
| `cancelled` | 요청 취소 | 필요할 때 새 controller 생성 |
| `disposed` | 네이티브 참조 해제 | controller 재사용 금지 |

`network`, `elapsedMilliseconds`, `nativeCode`는 SDK가 값을 주지 않으면 `null`입니다.

## 12. 오류 처리

동기 API 실패는 `NapMxError`, 잘못된 호출 순서는 `StateError`로 전달될 수 있습니다. 이벤트 스트림의 실패 이벤트에도 `NapMxError`가 포함됩니다.

```dart
try {
  await controller.load();
} on NapMxError catch (error) {
  if (error.isNoFill) {
    // no-fill은 보여 줄 광고가 없다는 뜻입니다. 바로 재요청하지 말고 슬롯을 숨깁니다.
    hideAdSlotTemporarily();
  } else if (error.isTimeout) {
    showContentWithoutAd();
  } else {
    reportAdError(error.code, error.nativeCode);
  }
} on StateError catch (error) {
  // 초기화 전 load, load 전 show, dispose 후 재사용 같은 앱 코드 오류입니다.
  debugPrint('invalid ad state: $error');
}
```

| 코드 | 원인과 확인 사항 |
|---|---|
| `invalid_configuration`, `invalid_ad_unit`, `invalid_request` | 키/ID 누락 또는 iOS 숫자 형식 오류 |
| `already_initialized` | 다른 값으로 중복 초기화 |
| `not_initialized` | 초기화 완료 전 광고 요청 |
| `already_loading`, `duplicate_request` | 같은 controller에 동시 요청 |
| `not_loaded` | 로드 성공 전 show 또는 로드 객체 소실 |
| `load_failed` | SDK 로드 실패. `nativeCode`와 공식 SDK 오류표 확인 |
| `timeout` | 플러그인 로드 제한 시간 초과 |
| `no_activity`, `no_view_controller` | 표시 가능한 활성 화면 없음 |
| `show_failed` | 네이티브 표시 실패 |
| `cancelled`, `disposed` | 요청 취소 또는 해제 후 접근 |
| `test_mode_unsupported` | iOS에서 전역 테스트 모드나 `testDeviceIds`를 요청함 |
| `mediation_configuration_unsupported` | iOS에서 Android용 mediation 맵을 전달함 |
| `unsupported_privacy` | Android에서 지원하지 않는 under-age 값을, iOS에서 `usPrivacyString`을 전달함 |

어댑터 누락을 포함한 네이티브 실패는 보통 `load_failed`와 플랫폼별 `nativeCode`로 전달됩니다. Android의 공통 코드(`-1`~`-31`, 예: no-fill `-20`)와 iOS의 `-1`부터 `-8` 코드는 각각 [공식 Android](https://napmx.github.io/#/android/native/error-codes)와 [공식 iOS](https://napmx.github.io/#/ios/native/getting-started) 오류표를 확인하세요.

## 13. 화면 및 앱 수명주기

- Android에서는 Flutter Activity가 재생성될 수 있습니다. 플러그인은 새 Activity를 다시 연결하지만, 이전 화면의 controller를 새 화면에서 재사용하지 않는 구성이 안전합니다.
- iOS는 현재 활성화된 화면(Scene)의 ViewController에 광고를 표시합니다. 앱이 시작되기 전이나 백그라운드에 있을 때는 전면 광고를 표시하지 않습니다.
- 화면을 나갈 때 이벤트 구독과 controller를 함께 해제합니다.
- 화면 재진입 또는 전면 광고 `show()` 이후 다음 광고에는 새 controller를 만듭니다.
- 앱이 다시 열릴 때마다 광고를 반복 요청하지 않습니다.
- 네트워크 전환, no-fill, timeout 뒤 재시도는 간격을 점점 늘리고 최대 횟수를 정해 둡니다.

## 14. Sample 앱 실행

```bash
cd example

# Windows PowerShell
Copy-Item config/example.json config/local.json

# macOS/Linux
cp config/example.json config/local.json

# config/local.json에 발급받은 테스트 값 입력 후 실행
flutter run --dart-define-from-file=config/local.json
```

Sample 앱에서 다음을 확인할 수 있습니다.

- 초기화 전 요청 차단
- 포맷별 load/show/dispose 상태
- 오류 코드와 native code
- SDK가 알려 준 응답 네트워크
- 요청 소요 시간
- reward transaction ID
- 다크 모드, SafeArea, 작은 화면과 글자 확대

## 15. 출시 전 체크리스트

- [ ] Android와 iOS에 각각 올바른 Media Key/AdUnit ID를 사용했다.
- [ ] 운영 ID가 Git, 이슈, CI 로그에 노출되지 않았다.
- [ ] 사용하는 선택 어댑터만 설치했다.
- [ ] 네트워크별 App ID와 초기화를 완료했다.
- [ ] Google을 사용한다면 입찰 광고 소스를 호환 버전으로 추가하고 Debug Options Menu로 어댑터 상태를 확인했다.
- [ ] 개인정보 선택을 SDK 초기화보다 먼저 확정했다.
- [ ] ATT 요청 여부와 문구를 앱 정책에 맞게 결정했다.
- [ ] Privacy Manifest와 SKAdNetwork 목록을 사용하는 의존성 기준으로 검토했다.
- [ ] 배너·네이티브·동영상이 작은 화면과 글자 확대에서 잘리지 않는다.
- [ ] 전면 광고가 활성 화면에서 `load → show` 순서로 동작한다.
- [ ] 보상을 `rewarded` 콜백에서만 지급하고 transaction ID 중복을 차단했다.
- [ ] 화면 종료·재진입·백그라운드 복귀 후에도 광고가 정상 동작한다.
- [ ] no-fill/timeout 뒤 바로 반복 재요청하지 않는다.
- [ ] 두 플랫폼 실기기에서 테스트 지면으로 최종 검증했다.

문제가 재현되면 플랫폼, 플러그인 버전, 네이티브 SDK 버전, 광고 포맷, 오류 code/nativeCode, 재현 순서를 정리하되 Media Key와 AdUnit ID 원문은 공개 이슈에 첨부하지 마세요.

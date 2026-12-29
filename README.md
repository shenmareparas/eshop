<h1 align="center">E-Shop</h1>

An Android shopping demo built with Flutter and Firebase. Browse DummyJSON products as a guest or sign in and see discounts controlled by Remote Config.

[Watch the demo on YouTube](https://youtu.be/qthu4VJdIV0)

## Configure Firebase

1. Register an Android app named `com.example.pingolearn` in a Firebase development project. Replace the local `android/app/google-services.json` with your configuration.
2. Enable email/password authentication, Cloud Firestore and Cloud Storage. Registration saves profile data in `users` and uploads the selected profile image to Storage.
3. Publish a Boolean Remote Config parameter named `showDiscountedPrice`.

| Value | Product card |
| --- | --- |
| `false` | Shows the original price. |
| `true` | Shows the discounted price alongside the original and percentage off. A $50 item at 20% off costs $40. |

[Startup](lib/main.dart) fetches and activates the configuration with a one-hour minimum fetch interval. A newly published value may take another fetch to appear.

## Run locally

Select an Android device or emulator. The [lockfile](pubspec.lock) specifies Flutter 3.22+ and Dart 3.4+ within Dart 3.x. The [manifest](pubspec.yaml) still lists an older Dart range.

```sh
git clone https://github.com/shenmareparas/eshop.git
cd eshop
flutter pub get
flutter run
```

## Explore the code

The [API service](lib/services/api_service.dart) reads `https://dummyjson.com/products`. The [product card](lib/widgets/product_card.dart) applies the display setting. [UserProvider](lib/providers/user_provider.dart) loads the signed-in user’s profile.

Contact [Paras Shenmare](mailto:shenmareparas@gmail.com) with feedback.

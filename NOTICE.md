# NOTICE: MeshRelay ATAK Plugin

Copyright (c) 2025-2026 R3 Systems. The MeshRelay ATAK Plugin is licensed under the terms in [LICENSE](LICENSE).

## TAK Software

The plugin is distributed for use with the TAK Software (ATAK-CIV and the TAK SDK), which is licensed by its owners under the TAK Software License Agreement. The plugin does not include ATAK or any part of the TAK SDK libraries; ATAK provides them at run time.

The plugin was started from the plugin template that ships with the TAK SDK. The parts listed below were derived from that template. They remain under the TAK Software License Agreement, and R3 Systems' licence covers only its changes to them. All other parts of the plugin are original work of R3 Systems.

Parts derived from the TAK SDK plugin template (paths in the plugin's source, for plugin version 1.2):

| Part | Notes |
|---|---|
| `app/src/main/java/.../plugin/PluginNativeLoader.java` | Native-library loader, started from the template's loader and since rewritten |
| `app/src/main/java/.../plugin/ATAKPTTPlugin.java` | Plugin entry class, started from the template's `PluginTemplate.java` (plugin lifecycle, toolbar button and pane set-up); the rest of the class is R3 Systems' work |
| `app/src/main/AndroidManifest.xml` | Plugin discovery activity and template manifest entries |
| `app/src/main/assets/plugin.xml` | Plugin descriptor |
| `app/src/main/res/drawable/btn_gray.xml`, `new_dark_button_bg.xml`, `new_dark_button_disabled.xml`, `new_dark_button_selected.xml` | Template button styles (two of them recoloured) |
| `app/src/main/res/values/dimen.xml`, `styles.xml`, `colors.xml`, `strings.xml` | Template resource files (`colors.xml` and `strings.xml` extended) |
| `app/src/main/res/xml/com_android_vending_archive_opt_out.xml` | Template file |
| `app/src/gov/res/values/strings.xml` | Template file |
| `app/src/test/java/com/atakmap/android/test/ExampleTest.java` | Template unit test (not part of the plugin APK) |
| `app/build.gradle`, `build.gradle`, `settings.gradle`, `gradle.properties`, `gradle/versions.gradle`, `gradle/typst.gradle`, `template.local.properties` | Template build files (adapted) |
| `app/proguard-gradle.txt`, `app/proguard-gradle-repackage.txt` | Template ProGuard configuration (adapted) |

The plugin's build uses the Gradle Wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/`), which is licensed under the Apache License, Version 2.0, and is not part of the plugin APK.

## Third-party libraries and sounds

The third-party libraries inside the plugin, with their licences, are listed in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt). They include Google Play services (Nearby Connections), which Google provides under its own terms, not as open source. The seven PTT tone sounds (floor granted, floor denied, channel busy, queued, PTT released, connection lost and connection restored) are original work of R3 Systems.

## Trademarks

ATAK and TAK are trademarks of the TAK Product Center. MeshRelay is not affiliated with or endorsed by the TAK Product Center, Google, Samsung or any radio or accessory manufacturer. Names are trademarks of their owners.

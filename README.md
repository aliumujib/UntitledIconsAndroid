# Untitled Icons for Android

An unofficial library of 1,100+ free SVG icons for Android, based on the Untitled UI Icons pack. This clean, consistent, and neutral icon library is crafted specifically for modern UI design in Android applications.

## Features

- 1,100+ free SVG icons
- Clean and consistent design
- Neutral style suitable for various UI designs
- Optimized for Android development
- Easy integration with Jetpack Compose

## Download

[![Maven Central](https://img.shields.io/maven-central/v/io.github.being-eyram/untitled-icons-android?color=G&style=for-the-badge)](https://search.maven.org/artifact/io.github.being-eyram/untitled-icons-android)

### Gradle

Add the dependency below to your **module**'s `build.gradle` file:

```gradle
dependencies {
    implementation "io.github.being-eyram:untitled-icons-android:1.0.0"
}
```

## Usage

```kotlin
UntitledUI.Linear.IconName
```

For example, you can use Untitled Icons in a Jetpack Compose project as seen below:

```kotlin
Icon(
    painter = painterResource(UntitledIcons.ArchiveSlash),
    contentDescription = null, 
    tint = Color.Red
)
```

## License

```
Distributed under the MIT License

Copyright (c) 2024 Abdul-Mujeeb Aliu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
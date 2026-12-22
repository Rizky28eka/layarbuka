<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Layarbuka: animated splash screen

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Layarbuka is a splash screen experiment. An animated GIF and typewriter text play while the app starts, then the user lands on a register page.

**Product form:** a small Flutter app that shows one technique. It is not a full product.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

The first second of an app sets its tone. This project tries a splash built inside Flutter instead of a static native image, so text and motion can follow the brand.

## Features

**Splash**
- Animated GIF with typewriter text from animated_text_kit.
- Timed hand-off to the register page.
- Responsive sizing with responsive_sizer.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.3 <4.0.0`) |
| Interface | responsive_sizer, Google Fonts |
| Animation | animated_text_kit |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.3 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/layarbuka.git
cd layarbuka
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)

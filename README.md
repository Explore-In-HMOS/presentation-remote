> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/presentation-remote/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# PresentationRemote

This app demonstrates how to control a presentation app using wear engine.

# Preview

<div>
  <img src="screenshots/1.png" width="24%">
  <img src="screenshots/2.png" width="24%">
  <img src="screenshots/3.png" width="24%">
  <img src="screenshots/4.png" width="24%">
</div>

# Use Cases

- Use wear engine to control your presentation.
- Go previous and next slides.
- Close presentation.

# Tech Stack

- **Languages**: ArkTS, ArkUI
- **Frameworks**: HarmonyOS SDK 5.1.0(18)
- **Tools**: DevEco Studio Version 5.1.1.830
- **Libraries**:
    - `@kit.ArkTS`
    - `@kit.WearEngine`

# Directory Structure

```
entry/src/main/ets/
├───components
│       Splash.ets
├───entryability
│       EntryAbility.ets
├───entrybackupability
│       EntryBackupAbility.ets
├───model
│       Presentation.ets
├───pages
│       Index.ets
└───util
        Engine.ets
```

# Constraints and Restrictions

## Supported Device

* Huawei Watch 5

# License

**PresentationRemote** is distributed under the terms of the MIT License
See the [LICENSE](./LICENSE) for more information.
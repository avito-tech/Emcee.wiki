Emcee can configure simulator prior running your tests. 

# Localization Settings

This object controls various language and keyboard settings.

# Complete JSON Example

```json
{
    "simulatorSettings": {
        "simulatorLocalizationSettings": {
            "localeIdentifier": "ru_US",
            "keyboards":  ["ru_RU@sw=Russian;hw=Automatic", "en_US@sw=QWERTY;hw=Automatic"],
            "passcodeKeyboards": ["ru_RU@sw=Russian;hw=Automatic", "en_US@sw=QWERTY;hw=Automatic"],
            "languages": ["ru-US", "en", "ru-RU"],
            "addingEmojiKeybordHandled": true,
            "enableKeyboardExpansion": true,
            "didShowInternationalInfoAlert": true
        },
        "watchdogSettings": {
            "bundleIds": ["sample.app"],
            "timeout": 42
        }
    }
}
```
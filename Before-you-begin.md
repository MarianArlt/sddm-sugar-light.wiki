# Take care of your sugar!

### You are about to learn how to get completely out of control.

First off some disclaimers: This theme was designed and written by a professional graphic designer and front-end developer. The themes defaults are sane in many ways and set with care to provide a flawless yet visually appealing login experience even on low end equipment. By customizing the theme you can possibly alter this experience to be less smooth or less appealing to others than yourself. Be aware of this.

All customizations are made by changing the values of pre-written variables inside a file named [`theme.conf`](https://github.com/MarianArlt/sddm-sugar-light/blob/master/theme.conf) which is **located in the top level directory** of the theme.  
The fastest way to do so after installation would be from the command line:
```
$ sudo nano /usr/share/sddm/themes/sugar-light/theme.conf
```
Wrap `string` values in double quotes `"my awesome-string"` and make sure not to delete any boolean value from the configuration file to ensure proper functionality.

### Index

This Wiki consists of detailed explanations for every variable found in the `theme.config` of Sugar Light. You can select one of the following links, which appear in order as they do in the file, to jump directly to its definition or browse the categories in the side bar to the right of this article.  

- [`Background=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#the-background)
- [`ScaleImageCropped=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#considerations)
- [`ScreenWidth=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/How-to-optimize#mind-your-actual-resolution)
- [`ScreenHeight=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/How-to-optimize#mind-your-actual-resolution)
- [`ThemeColor=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#overall-color-scheme)
- [`LoginHoverColor=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#overall-color-scheme)
- [`RoundCorners=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#layout-and-controls)
- [`ScreenPadding=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#layout-and-controls)
- [`Font=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#layout-and-controls)
- [`FontSize=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Change-the-looks#layout-and-controls)
- [`Locale=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Localization#time-and-date)
- [`HourFormat=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Localization#formats)
- [`DateFormat=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Localization#formats)
- [`ForceRightToLeft=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Interface-Behavior#layout-direction)
- [`ForceLastUser=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Interface-Behavior#user-interface)
- [`ForcePasswordFocus=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Interface-Behavior#user-interface)
- [`ForceHideCompletePassword=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Interface-Behavior#user-interface)
- [`HeaderText=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateUsernamePlaceholder=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslatePasswordPlaceholder=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateShowPassword=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateLoginFailed=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateLogin=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateSession=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateSuspend=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateReboot=`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
- [`TranslateShutdown`](https://github.com/MarianArlt/sddm-sugar-light/wiki/Translations#no-need-to-wait)
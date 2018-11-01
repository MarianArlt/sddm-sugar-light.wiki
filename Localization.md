# The never ending story

### Time and Date

This is probably one of those things people hate most in any Linux distribution and maybe even in other operating systems. For it is something so dead simple yet its implementation is confusing, inconsistent and just plain bad in a lot of cases.  
Sugar will take the locales of your system to generate its language and time formats by default. Please refer to the [Arch wiki](https://wiki.archlinux.org/index.php/Locale) if you want to know more about system locales, what they are and how to generate or change them.  
In most cases this should work as expected but in some other cases you might experience inconsistencies. Sugar makes it possible to hard set the locale for its clock to make you worry less about your system although it is recommended to get your system locales right before relying on this feature.  

`Locale=` accepts a `string` containing a common combination of a lowercase [standardized language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) joined with a low line to an uppercase [standardized country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). For Mexico this would be `"es_MX"` for example. Or `"de_AT"` for Austria.
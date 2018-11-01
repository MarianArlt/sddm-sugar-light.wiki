# The power of the force

### Layout direction

- `ForceRightToLeft=` is pretty much self-explanatory in that it reverses the whole layout, that is from left-to-right to right-to-left. This is especially useful if you're on a language that reads from right to left but your system or SDDM won't respect that by default.  
Nevertheless you can also just push the login interface to the right of your screen if you like that better for whatever reason. (Theory has it that most people read from left to right, so the interface does have a favor on that side).

### User interface

- `ForceLastUser=` will automatically print the name of the last user who successfully logged into a session with SDDM in the corresponding input field if set to `true`. Some people might find this less secure in a shared system. In that case it might be set to `false` to have no hints to any user.

- `ForcePasswordFocus=` gives automatic focus to the password input field when the login manager starts if set to `true`. Together with the before mentioned variable this makes for a blazing fast login experience.

- `ForceHideCompletePassword=` hides each character of the password even as it is being entered if set to `true`. By default Sugar shows each character as you type it in and hides it when you type the next. Some people might find this insecure, especially on shared systems. In that case this option provides a safety feature.
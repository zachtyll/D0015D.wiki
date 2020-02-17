# Rule 1.1
Text alternatives: Add textual alternatives to all non-textual content so that it can be converted to formats that the user needs e.g. larger type font, braille, speech, symbols or translations.
When using pictures, the alt-text should describe the meaning of the picture. The alt-text should have the same functionality as the picture.
Decorative pictures which do not have a meaning or function should normally have an empty alt-text string or be used in CSS.

# Rule 1.3
Adjustable: Create content that can be presented in different ways without having information or structure disappear.
Separate structure from presentation so that the layout can be changed according to the device that is used to read the web-page.
In other words, use CSS to control how the website is displayed and let HTML only contain the structure.

# Rule 1.4
Eligibility: Make it as easy as possible to see and hear content. Never let colour be the defining information to separate elements. If you are using sound on the website you should be able to turn it on and off at your will.
Test if colours are eligible:
- Snooks Colour Contrast Check
- Web Accessibility Toolbar (IE)
- WCAG Contrast Checker (Firefox)

Text font sizes should be able to be increased at least 200% without losing content. This is separate from the zoom-function that most browsers provide. This helps poorly sighted users obtain textual information.

# Rule 2.1
Accessibility by keyboard: All functionality should be able to be navigated by only using the keyboard.
Create accesskeys/hotkeys: [link](http://www.w3schools.com/tags/att_global_accesskey.asp)

# Rule 2.4
Navigable: Allow the user to navigate, find content and determine where they are on the website. Use titles that describe the topic or purpose of the page.
Use HTML rubrics to structure content and use link-text to describe the purpose of the links.

# Rule 3.2
Predictability: Make sure that websites are presented in a predictable way. Do not change the order or the content of the navigation bar between different pages.

# Rule 4.1
Compatibility: Maximize compatibility with current and future user programs including aid-programs. Correct syntax helps aid-programs such as screen readers understand the website.
validation can be done via:
- [w3.org](http://validator.w3.org/)
- [w3.org/css-validator](http://jigsaw.w3.org/css-validator/)

# Validate HTML
Validation is very important to ensure that it is following the correct form of syntax. W3C has a tool for published websites to validate HTML. It is also able to validate files and by direct input.
You can specify exactly which markup language you have been using.
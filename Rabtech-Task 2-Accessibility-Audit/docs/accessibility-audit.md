# Accessibility Audit Report

## 1. Project Information

Website: W3C Before and After Demo – Before Version

URL: https://www.w3.org/WAI/demos/bad/before/home.html

Audit Tool: Google Lighthouse

Testing Method: Keyboard-only Navigation

Accessibility Score: 50

## 2. Keyboard Navigation Testing

- Tab navigation was working.
- Links and buttons showed visible focus.
- No text overlap was observed.
- Horizontal scrolling was working.

## 3. Accessibility Issues Identified

### Issue 1 – Images Missing Alternative Text

Priority: High

Description:
Lighthouse identified image elements that do not have an alt attribute.

User Impact:
Screen-reader users may not receive information conveyed by meaningful images.

Recommended Remediation:
Add meaningful alternative text to informative images. Use empty alt attributes for decorative images.

Evidence:
[Insert Screenshot 1]

### Issue 2 – Form Controls Missing Associated Labels

Priority: High

Description:
Lighthouse identified select elements without associated labels.

User Impact:
Screen-reader users may not understand what information a form control requests.

Recommended Remediation:
Add visible labels and associate them with form controls using matching for and id attributes.

Evidence:
[Insert Screenshot 2]

### Issue 3 – Links Without Discernible Names

Priority: High

Description:
Lighthouse identified links that do not have a discernible accessible name.

User Impact:
Screen-reader users may not understand the destination or purpose of links.

Recommended Remediation:
Provide meaningful link text or accessible names for icon-only links.

Evidence:
[Insert Screenshot 3]

### Issue 4 – Insufficient Colour Contrast

Priority: High

Description:
Lighthouse reported insufficient contrast between some foreground and background colour combinations.

Examples:
- Free Penguins
- More City Parks

User Impact:
People with low vision may have difficulty reading low-contrast text.

Recommended Remediation:
Use colour combinations that meet WCAG contrast requirements.

Evidence:
[Insert Screenshot 4]

### Issue 5 – HTML Document Missing Language Attribute

Priority: Medium

Description:
Lighthouse reported that the HTML element does not have a lang attribute.

User Impact:
Screen readers may not correctly identify the primary language of the webpage.

Recommended Remediation:
Add the appropriate language attribute to the HTML element.

Example:
<html lang="en">

Evidence:
[Insert Screenshot 5]

## 4. Remediation Priority Summary

| Issue | Priority |
|---|---|
| Missing image alt text | High |
| Missing form labels | High |
| Unnamed links | High |
| Insufficient colour contrast | High |
| Missing document language | Medium |

## 5. Conclusion

The accessibility audit identified five issues using Google Lighthouse.

The website received an accessibility score of 50.

The identified issues highlight areas that require improvement to provide a more accessible and user-friendly experience.
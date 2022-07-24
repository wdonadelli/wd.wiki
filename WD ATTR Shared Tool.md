# WD ATTR Shared Tool

The attribute's target is the containing element itself.

The attribute value corresponds to the name of the social network where you want to share the page address. Possible values are:

- evernote
- facebook
- linkedin
- reddit
- telegram
- twitter
- whatsapp

**Attention**! The way the social network defines the sharing link can be changed at any time, and it is not possible to guarantee the tool's operation at the same update speed. If you want to insert an image that represents the social network, you must do it manually.

The page URL will also be copied during the click.

```html
<button type="button" data-wd-shared="facebook">Facebook</button>
<button type="button" data-wd-shared="twitter">Twitter</button>
<button type="button" data-wd-shared="linkedin">LinkedIn</button>
```

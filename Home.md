# Mithril Booster Kit

```javascript
const mbk = require('mithril-booster-kit');

const User = mbk.createModel({
  name: {
    label: '名前',
    type: 'text',
    validate: [{
      type: 'required',
      enabled: true,
    }],
    onChange(value) {
    },
    sanitize(value) {
      return value.trim();
    },
    show(value) {
      return `誕生日: ${value}`;
    },
  },
});
```
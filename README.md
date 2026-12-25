# arabic-csv-fix

Repair garbled Arabic in CSV files and save them for Excel. **[Use it in your browser](https://osman1159ss-bot.github.io/csv/)**

<p dir="rtl">يصلح ملفات CSV اللي يطلع فيها العربي رموز، ويحفظها بشكل يفهمه إكسل. <a href="https://osman1159ss-bot.github.io/csv/">جرّبها في المتصفح</a>.</p>

Turns `Ø§Ù„Ø³Ù„Ø§Ù…`, `ÇáÓáÇã` and similar garbage back into Arabic, one cell at a time, so healthy cells stay as they are. The result is saved as UTF-8 with a BOM, which tells Excel the encoding.

One JavaScript file with no dependencies. It works in Node and in browsers.

## In code

```js
const Encoding = require('./encoding.js');

const { encoding } = Encoding.detect(bytes);                  // 'windows-1256', 'utf-8', ...
const text = Encoding.repair(Encoding.decode(bytes, encoding));
fs.writeFileSync('fixed.csv', Encoding.forExcel(text));
```

In a page, load `encoding.js` with a script tag and use `window.Encoding`.

## On the command line

```sh
node encoding.js data.csv > fixed.csv
```

## Limits

- Some programs erase letters while garbling the text, most often ف. An erased letter cannot be recovered, and you will see � in its place. If you still have the original file, start from that.
- If the whole text is one letter or a short word, the tool may leave it alone, because that is too little to be sure. More text from the same file usually settles it.
- Healthy cells stay as they are, including French, Turkish or Persian ones. But symbols you wrote on purpose, for example in an article about this problem, will be turned into Arabic.
- It recognises Unicode and the Arabic encodings. It does not recognise old Russian or Greek files and will read them wrongly, so check the result.
- The copy starts with an invisible mark called a BOM, which tells Excel the encoding. If you upload the file to another program, it may take the mark as part of the first column's name.

## Background

Public reports of this problem:

- https://github.com/getodk/central-backend/issues/792
- https://github.com/payloadcms/payload/issues/13929

## Tests

```sh
npm test
```

## License

[MIT](LICENSE)

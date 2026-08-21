# FormulaSaathi 🧮

Hindi ya English — jaise bhi comfortable ho, apna Excel sawaal likhiye aur **formula, ek real example, aur simple layman-language explanation** ek saath paayiye.

## Kya karta hai

- Search box me query likhein — Hinglish, Hindi ya English, jaisa bhi type karna aasan lage
  (e.g. `"do sheet ka data match karna hai"`, `"age from date of birth"`, `"duplicate nikalna"`)
- App keyword-matching se sabse relevant Excel formulas dhoondh kar dikhata hai
- Har result ke saath: copy-paste ready formula, ek real-world example, aur do-line explanation (Hindi + English)
- **Excel version selector** — Excel 365/2021, 2016/2019, ya 2007–2013. Agar version pata na ho, tool automatically sabse purane/compatible formula dikhata hai (jo har version me chalega), taaki koi bhi bina dikkat use kar sake
- ~40 common Excel needs cover karta hai: Lookup (VLOOKUP/INDEX-MATCH/XLOOKUP), conditional sum/count (SUMIF/COUNTIFS), IF logic, text cleanup, dates & age calculation, duplicates/unique lists, rank/%, aur EMI/GST jaisi finance formulas

## Tech

Ek single self-contained `index.html` file hai — koi backend, koi build step, koi external dependency (Google Fonts ke alawa) nahi. Poori tarah client-side chalta hai, isliye:

- Kisi bhi static host (GitHub Pages, Netlify, ya seedha double-click karke browser me) par chal jaata hai
- Koi user data kahin bhejta nahi — sab kuch browser ke andar hi processed hota hai

### Run karna

Bas `index.html` ko kisi bhi browser me kholein, ya GitHub Pages enable kar dein.

## Extend karna

Naye formulas add karne ke liye `index.html` ke andar `<script>` tag me `DB` array me ek naya object jodein — fields: `id`, `cat` (category), `hi`/`en` (title), `kw` (search keywords), `legacy`/`mid`/`modern` (version ke hisab se formula variants), aur `ex` (example).

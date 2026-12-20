# XSS — 5 Labs Map

Ek hi vulnerability class, paanch alag jagah. Har lab me asal galti ek hi thi:
user input ko data ki jagah code/markup ki tarah treat kiya gaya. Farak sirf
context ka tha, aur context ne payload decide kiya.

| # | Lab | Input kahan gaya | Asli vulnerability | Payload ka tareeka |
|---|---|---|---|---|
| 1 | Reflected XSS | `search` parameter, results page ke HTML text me | Server ne input bina encode kiye HTML me dala; `< >` bhi encode nahi | Naya tag: `<script>alert(1)</script>` |
| 2 | Stored XSS | Blog comment, database me save hokar har visitor ko dikha | Comment bina encode kiye save aur render hua | Comment me `<script>alert(1)</script>` |
| 3 | DOM XSS | URL ka `search` hissa, browser ke JavaScript me | Client-side JS ne `location.search` (source) ko `document.write` (sink) me bina saaf kiye dala; input tracker `img` ke `src` attribute me gaya | Attribute band karke naya tag: `"><svg onload=alert(1)>` |
| 4 | Attribute XSS | Search box ke `value="..."` attribute me | `< >` encode the, lekin double quote `"` encode nahi tha | Value band karke naya event attribute: `"onmouseover="alert(1)` |
| 5 | JavaScript string XSS | `var searchTerms = '...';` string ke andar | `< >` encode the, lekin single quote `'` escape nahi tha | String band karke expression: `'-alert(1)-'` |

## Har lab ki ek-line seekh

1. **Reflected:** Victim ko crafted link click karwana padta hai.
2. **Stored:** Payload save ho jata hai, isliye har visitor bina link ke shikar banta hai — zyada khatarnak.
3. **DOM:** Galti server ki nahi, browser me chalne wale JavaScript ki hai — source se sink tak ka flow dekhna padta hai.
4. **Attribute:** Tag band ho to bhi quote khula ho to naya attribute ghus sakta hai.
5. **JavaScript string:** String ke andar band input quote todkar code ban sakta hai; operator sirf code ko valid rakhta hai.

## Common root cause aur fix

- Root cause: context ke hisaab se output encoding nahi hui. HTML text,
  attribute aur JavaScript string — teeno ki encoding alag hoti hai.
- Fix: har context me sahi encoding/escaping, auto-escaping templates,
  DOM me `textContent` jaise safe API, aur CSP defense-in-depth ke liye.
- Method: marker → context → encoding test → payload.

# ਡੱਬੇ ਅਤੇ ਹੀਰੇ

[![ਡੱਬੇ ਅਤੇ ਹੀਰੇ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/bd-pa.png)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/bd-screen-pa.pdf)

ਮੋਡੈਲਿਟੀ ਤਰਕ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ। ਇਹ ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ _[Boxes and Diamonds](https://bd.openlogicproject.org/)_ ਹੈ, ਪੰਜਾਬੀ ਵਿੱਚ।

ਮੋਡੈਲਿਟੀ ਤਰਕ, ਭਾਵ "ਜ਼ਰੂਰ ਹੋਵੇਗਾ" ਅਤੇ "ਹੋ ਸਕਦਾ ਹੈ" ਦੇ ਤਰਕ ਦੀ ਕਿਤਾਬ: ਸੰਭਵ ਦੁਨੀਆਵਾਂ ਵਾਲੇ ਮਾਡਲ, ਨਿਗਮਨ, ਪੂਰਨਤਾ, ਫ਼ਿਲਟ੍ਰੇਸ਼ਨ ਅਤੇ ਟੈਬਲੋ; ਅਤੇ ਉਸ ਤੋਂ ਬਾਅਦ ਇੰਟਿਊਸ਼ਨਿਸਟਿਕ ਤਰਕ, ਤੱਥ-ਉਲਟ ਕਥਨ, ਅਤੇ ਸਮੇਂ ਅਤੇ ਗਿਆਨ ਦੇ ਤਰਕ।

- [ਸਕ੍ਰੀਨ 'ਤੇ ਪੜ੍ਹਨ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/bd-screen-pa.pdf)
- [ਛਾਪਣ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/bd-print-pa.pdf), ਅਤੇ ਉਸਦਾ [ਕਵਰ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/bd-print-cover-pa.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/bd-pa.epub)

ਇਸ ਫੋਲਡਰ ਵਿੱਚ ਸਿਰਫ਼ ਉਹ ਫ਼ਾਈਲਾਂ ਹਨ ਜੋ ਇਸੇ ਕਿਤਾਬ ਦੀਆਂ ਹਨ। ਅਧਿਆਇ [ਪੰਜਾਬੀ ਵਾਲੇ Open Logic Text](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN) ਤੋਂ ਆਉਂਦੇ ਹਨ।

## PDF ਆਪ ਬਣਾਉਣਾ

ਤੁਹਾਨੂੰ ਚਾਹੀਦੇ ਹਨ TeX Live, [OpenLogic](https://github.com/OpenLogicProject/OpenLogic) ਅਤੇ ਉਸਦੀਆਂ ਤਸਵੀਰਾਂ:

```sh
git clone https://github.com/OpenLogicProject/OpenLogic.git
cd OpenLogic/assets
git clone https://github.com/OpenLogicProject/portraits.git
git clone https://github.com/OpenLogicProject/photos.git
cd ../locale
git clone https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN.git pa
cd pa/textbooks/boxes-and-diamonds
latexmk -r ../../latexmkrc bd-screen.tex
```

`bd-screen.tex` ਨਾਲ ਸਕ੍ਰੀਨ ਵਾਲੀ ਰੰਗਦਾਰ ਕਿਤਾਬ ਬਣਦੀ ਹੈ, `bd-print.tex` ਨਾਲ ਛਪਾਈ ਵਾਲੀ ਕਾਲੀ-ਚਿੱਟੀ ਕਿਤਾਬ।

ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ, ਅਤੇ ਕਿਸੇ ਇਨਸਾਨ ਨੇ ਇਸਨੂੰ ਨਹੀਂ ਜਾਂਚਿਆ। ਕਿਸ ਨੇ ਕੀ ਕੀਤਾ, ਇਹ [ਮੁੱਖ ਪੰਨੇ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN) 'ਤੇ ਲਿਖਿਆ ਹੈ।

ਲਾਇਸੰਸ: [ਕ੍ਰੀਏਟਿਵ ਕਾਮਨਜ਼ ਐਟਰੀਬਿਊਸ਼ਨ 4.0 ਇੰਟਰਨੈਸ਼ਨਲ](https://creativecommons.org/licenses/by/4.0/)। ਅੰਗਰੇਜ਼ੀ ਕਿਤਾਬ 'ਤੇ ਵੀ ਇਹੀ ਲਾਇਸੰਸ ਹੈ। ਕਵਰ ਅਤੇ ਕਿਤਾਬ ਦੇ ਅੰਦਰਲੇ ਚਿੱਤਰ [ਮੈਥਿਊ ਲੀਡਬੀਟਰ](http://mattleadbeater.com) ਨੇ ਬਣਾਏ ਹਨ (CC BY-NC 4.0); ਫ਼ੋਟੋਆਂ ਦੀਆਂ ਆਪਣੀਆਂ ਸ਼ਰਤਾਂ ਹਨ, ਜੋ ਕਿਤਾਬ ਦੇ ਅਖੀਰ ਵਿੱਚ ਲਿਖੀਆਂ ਹਨ।

---
title: 'ਡੱਬੇ ਅਤੇ ਹੀਰੇ ਮੋਡੈਲਿਟੀ ਤਰਕ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ'
lang: pa
author:
- Richard Zach
- Open Logic Project
description: |
  ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ Boxes and Diamonds, ਪੰਜਾਬੀ ਵਿੱਚ। ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ। ਮੋਡੈਲਿਟੀ ਤਰਕ, ਭਾਵ "ਜ਼ਰੂਰ ਹੋਵੇਗਾ" ਅਤੇ "ਹੋ ਸਕਦਾ ਹੈ" ਦੇ ਤਰਕ ਦੀ ਕਿਤਾਬ: ਸੰਭਵ ਦੁਨੀਆਵਾਂ ਵਾਲੇ ਮਾਡਲ, ਨਿਗਮਨ, ਪੂਰਨਤਾ, ਫ਼ਿਲਟ੍ਰੇਸ਼ਨ ਅਤੇ ਟੈਬਲੋ; ਅਤੇ ਉਸ ਤੋਂ ਬਾਅਦ ਇੰਟਿਊਸ਼ਨਿਸਟਿਕ ਤਰਕ, ਤੱਥ-ਉਲਟ ਕਥਨ, ਅਤੇ ਸਮੇਂ ਅਤੇ ਗਿਆਨ ਦੇ ਤਰਕ।
---

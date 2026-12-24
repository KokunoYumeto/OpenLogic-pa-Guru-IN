# ਅਪੂਰਨਤਾ ਅਤੇ ਕੰਪਿਊਟੇਬਿਲਿਟੀ

[![ਅਪੂਰਨਤਾ ਅਤੇ ਕੰਪਿਊਟੇਬਿਲਿਟੀ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/ic-pa.png)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/ic-screen-pa.pdf)

ਗੋਡਲ ਦੀਆਂ ਥਿਊਰਮਾਂ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ। ਇਹ ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ _[Incompleteness and Computability](https://ic.openlogicproject.org/)_ ਹੈ, ਪੰਜਾਬੀ ਵਿੱਚ।

ਕੰਪਿਊਟੇਬਿਲਿਟੀ ਅਤੇ ਗੋਡਲ ਦੀਆਂ ਦੋ ਅਪੂਰਨਤਾ-ਥਿਊਰਮਾਂ ਦੀ ਕਿਤਾਬ: ਰਿਕਰਸਿਵ ਫਲਨ; ਫ਼ਾਰਮੂਲਿਆਂ ਅਤੇ ਨਿਗਮਨਾਂ ਨੂੰ ਸੰਖਿਆਵਾਂ ਵਿੱਚ ਕਿਵੇਂ ਬਦਲੀਏ; ਅਪੂਰਨਤਾ ਦੀ ਪਹਿਲੀ ਅਤੇ ਦੂਜੀ ਥਿਊਰਮ; ਰੌਸਰ, ਲੋਬ ਅਤੇ ਤਾਰਸਕੀ ਦੀਆਂ ਥਿਊਰਮਾਂ; ਅੰਕਗਣਿਤ ਦੇ ਮਾਡਲ; ਦੂਜੇ ਦਰਜੇ ਦਾ ਤਰਕ ਅਤੇ ਲੈਮਡਾ ਕੈਲਕੁਲਸ।

- [ਸਕ੍ਰੀਨ 'ਤੇ ਪੜ੍ਹਨ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/ic-screen-pa.pdf)
- [ਛਾਪਣ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/ic-print-pa.pdf), ਅਤੇ ਉਸਦਾ [ਕਵਰ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/ic-print-cover-pa.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/ic-pa.epub)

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
cd pa/textbooks/incompleteness-computability
latexmk -r ../../latexmkrc ic-screen.tex
```

`ic-screen.tex` ਨਾਲ ਸਕ੍ਰੀਨ ਵਾਲੀ ਰੰਗਦਾਰ ਕਿਤਾਬ ਬਣਦੀ ਹੈ, `ic-print.tex` ਨਾਲ ਛਪਾਈ ਵਾਲੀ ਕਾਲੀ-ਚਿੱਟੀ ਕਿਤਾਬ।

ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ, ਅਤੇ ਕਿਸੇ ਇਨਸਾਨ ਨੇ ਇਸਨੂੰ ਨਹੀਂ ਜਾਂਚਿਆ। ਕਿਸ ਨੇ ਕੀ ਕੀਤਾ, ਇਹ [ਮੁੱਖ ਪੰਨੇ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN) 'ਤੇ ਲਿਖਿਆ ਹੈ।

ਲਾਇਸੰਸ: [ਕ੍ਰੀਏਟਿਵ ਕਾਮਨਜ਼ ਐਟਰੀਬਿਊਸ਼ਨ 4.0 ਇੰਟਰਨੈਸ਼ਨਲ](https://creativecommons.org/licenses/by/4.0/)। ਅੰਗਰੇਜ਼ੀ ਕਿਤਾਬ 'ਤੇ ਵੀ ਇਹੀ ਲਾਇਸੰਸ ਹੈ। ਕਵਰ ਅਤੇ ਕਿਤਾਬ ਦੇ ਅੰਦਰਲੇ ਚਿੱਤਰ [ਮੈਥਿਊ ਲੀਡਬੀਟਰ](http://mattleadbeater.com) ਨੇ ਬਣਾਏ ਹਨ (CC BY-NC 4.0); ਫ਼ੋਟੋਆਂ ਦੀਆਂ ਆਪਣੀਆਂ ਸ਼ਰਤਾਂ ਹਨ, ਜੋ ਕਿਤਾਬ ਦੇ ਅਖੀਰ ਵਿੱਚ ਲਿਖੀਆਂ ਹਨ।

---
title: 'ਅਪੂਰਨਤਾ ਅਤੇ ਕੰਪਿਊਟੇਬਿਲਿਟੀ ਗੋਡਲ ਦੀਆਂ ਥਿਊਰਮਾਂ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ'
lang: pa
author:
- Richard Zach
- Open Logic Project
description: |
  ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ Incompleteness and Computability, ਪੰਜਾਬੀ ਵਿੱਚ। ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ। ਕੰਪਿਊਟੇਬਿਲਿਟੀ ਅਤੇ ਗੋਡਲ ਦੀਆਂ ਦੋ ਅਪੂਰਨਤਾ-ਥਿਊਰਮਾਂ ਦੀ ਕਿਤਾਬ: ਰਿਕਰਸਿਵ ਫਲਨ; ਫ਼ਾਰਮੂਲਿਆਂ ਅਤੇ ਨਿਗਮਨਾਂ ਨੂੰ ਸੰਖਿਆਵਾਂ ਵਿੱਚ ਕਿਵੇਂ ਬਦਲੀਏ; ਅਪੂਰਨਤਾ ਦੀ ਪਹਿਲੀ ਅਤੇ ਦੂਜੀ ਥਿਊਰਮ; ਰੌਸਰ, ਲੋਬ ਅਤੇ ਤਾਰਸਕੀ ਦੀਆਂ ਥਿਊਰਮਾਂ; ਅੰਕਗਣਿਤ ਦੇ ਮਾਡਲ; ਦੂਜੇ ਦਰਜੇ ਦਾ ਤਰਕ ਅਤੇ ਲੈਮਡਾ ਕੈਲਕੁਲਸ।
---

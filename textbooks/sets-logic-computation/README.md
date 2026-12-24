# ਸਮੂਹ, ਤਰਕ, ਕੰਪਿਊਟੇਸ਼ਨ

[![ਸਮੂਹ, ਤਰਕ, ਕੰਪਿਊਟੇਸ਼ਨ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/slc-pa.png)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/slc-screen-pa.pdf)

ਮੈਟਾ-ਤਰਕ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ। ਇਹ ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ _[Sets, Logic, Computation](https://slc.openlogicproject.org/)_ ਹੈ, ਪੰਜਾਬੀ ਵਿੱਚ।

ਮੈਟਾ-ਤਰਕ ਦੀ ਪਹਿਲੀ ਕਿਤਾਬ: ਸਮੂਹ, ਫਲਨ ਅਤੇ ਸੰਬੰਧ; ਪਹਿਲੇ ਦਰਜੇ ਦਾ ਤਰਕ ਅਤੇ ਉਸਦੀਆਂ ਦੋ ਨਿਗਮਨ ਪ੍ਰਣਾਲੀਆਂ, ਸੀਕਵੈਂਟ ਕੈਲਕੁਲਸ ਅਤੇ ਕੁਦਰਤੀ ਨਿਗਮਨ; ਪੂਰਨਤਾ ਅਤੇ ਕੰਪੈਕਟਨੈੱਸ ਦੀਆਂ ਥਿਊਰਮਾਂ; ਅਤੇ ਟਿਊਰਿੰਗ ਮਸ਼ੀਨਾਂ, ਜਿਹਨਾਂ ਤੋਂ ਪਤਾ ਲੱਗਦਾ ਹੈ ਕਿ ਕੁਝ ਸਵਾਲਾਂ ਦਾ ਜਵਾਬ ਕੋਈ ਮਸ਼ੀਨ ਕਦੇ ਨਹੀਂ ਦੇ ਸਕਦੀ।

- [ਸਕ੍ਰੀਨ 'ਤੇ ਪੜ੍ਹਨ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/slc-screen-pa.pdf)
- [ਛਾਪਣ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/slc-print-pa.pdf), ਅਤੇ ਉਸਦਾ [ਕਵਰ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/slc-print-cover-pa.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/slc-pa.epub)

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
cd pa/textbooks/sets-logic-computation
latexmk -r ../../latexmkrc slc-screen.tex
```

`slc-screen.tex` ਨਾਲ ਸਕ੍ਰੀਨ ਵਾਲੀ ਰੰਗਦਾਰ ਕਿਤਾਬ ਬਣਦੀ ਹੈ, `slc-print.tex` ਨਾਲ ਛਪਾਈ ਵਾਲੀ ਕਾਲੀ-ਚਿੱਟੀ ਕਿਤਾਬ।

ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ, ਅਤੇ ਕਿਸੇ ਇਨਸਾਨ ਨੇ ਇਸਨੂੰ ਨਹੀਂ ਜਾਂਚਿਆ। ਕਿਸ ਨੇ ਕੀ ਕੀਤਾ, ਇਹ [ਮੁੱਖ ਪੰਨੇ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN) 'ਤੇ ਲਿਖਿਆ ਹੈ।

ਲਾਇਸੰਸ: [ਕ੍ਰੀਏਟਿਵ ਕਾਮਨਜ਼ ਐਟਰੀਬਿਊਸ਼ਨ 4.0 ਇੰਟਰਨੈਸ਼ਨਲ](https://creativecommons.org/licenses/by/4.0/)। ਅੰਗਰੇਜ਼ੀ ਕਿਤਾਬ 'ਤੇ ਵੀ ਇਹੀ ਲਾਇਸੰਸ ਹੈ। ਕਵਰ ਅਤੇ ਕਿਤਾਬ ਦੇ ਅੰਦਰਲੇ ਚਿੱਤਰ [ਮੈਥਿਊ ਲੀਡਬੀਟਰ](http://mattleadbeater.com) ਨੇ ਬਣਾਏ ਹਨ (CC BY-NC 4.0); ਫ਼ੋਟੋਆਂ ਦੀਆਂ ਆਪਣੀਆਂ ਸ਼ਰਤਾਂ ਹਨ, ਜੋ ਕਿਤਾਬ ਦੇ ਅਖੀਰ ਵਿੱਚ ਲਿਖੀਆਂ ਹਨ।

---
title: 'ਸਮੂਹ, ਤਰਕ, ਕੰਪਿਊਟੇਸ਼ਨ ਮੈਟਾ-ਤਰਕ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ'
lang: pa
author:
- Richard Zach
- Open Logic Project
description: |
  ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ Sets, Logic, Computation, ਪੰਜਾਬੀ ਵਿੱਚ। ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ। ਮੈਟਾ-ਤਰਕ ਦੀ ਪਹਿਲੀ ਕਿਤਾਬ: ਸਮੂਹ, ਫਲਨ ਅਤੇ ਸੰਬੰਧ; ਪਹਿਲੇ ਦਰਜੇ ਦਾ ਤਰਕ ਅਤੇ ਉਸਦੀਆਂ ਦੋ ਨਿਗਮਨ ਪ੍ਰਣਾਲੀਆਂ, ਸੀਕਵੈਂਟ ਕੈਲਕੁਲਸ ਅਤੇ ਕੁਦਰਤੀ ਨਿਗਮਨ; ਪੂਰਨਤਾ ਅਤੇ ਕੰਪੈਕਟਨੈੱਸ ਦੀਆਂ ਥਿਊਰਮਾਂ; ਅਤੇ ਟਿਊਰਿੰਗ ਮਸ਼ੀਨਾਂ, ਜਿਹਨਾਂ ਤੋਂ ਪਤਾ ਲੱਗਦਾ ਹੈ ਕਿ ਕੁਝ ਸਵਾਲਾਂ ਦਾ ਜਵਾਬ ਕੋਈ ਮਸ਼ੀਨ ਕਦੇ ਨਹੀਂ ਦੇ ਸਕਦੀ।
---

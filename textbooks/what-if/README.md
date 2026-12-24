# ਜੇ ਇੰਝ ਹੁੰਦਾ ਤਾਂ?

[![ਜੇ ਇੰਝ ਹੁੰਦਾ ਤਾਂ?](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/wi-pa.png)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/wi-screen-pa.pdf)

ਗ਼ੈਰ-ਕਲਾਸੀਕਲ ਤਰਕਾਂ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ। ਇਹ ਔਡਰੀ ਯਾਪ ਅਤੇ ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ _[What If?](https://builds.openlogicproject.org/textbooks/what-if/)_ ਹੈ, ਪੰਜਾਬੀ ਵਿੱਚ।

ਉਹਨਾਂ ਤਰਕਾਂ ਦੀ ਕਿਤਾਬ ਜੋ ਕਲਾਸੀਕਲ ਤਰਕ ਤੋਂ ਵੱਖਰਾ ਰਾਹ ਫੜਦੇ ਹਨ ਜਾਂ ਉਸ ਤੋਂ ਅੱਗੇ ਜਾਂਦੇ ਹਨ: ਕਈ ਮੁੱਲਾਂ ਵਾਲੇ ਤਰਕ, ਮੋਡੈਲਿਟੀ ਤਰਕ, ਤੱਥ-ਉਲਟ ਕਥਨਾਂ ਦੇ ਤਰਕ, ਇੰਟਿਊਸ਼ਨਿਸਟਿਕ ਤਰਕ ਅਤੇ ਸਵੈ-ਵਿਰੋਧ ਝੱਲਣ ਵਾਲੇ ਤਰਕ।

- [ਸਕ੍ਰੀਨ 'ਤੇ ਪੜ੍ਹਨ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/wi-screen-pa.pdf)
- [ਛਾਪਣ ਲਈ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/wi-print-pa.pdf), ਅਤੇ ਉਸਦਾ [ਕਵਰ (PDF)](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/wi-print-cover-pa.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN/releases/latest/download/wi-pa.epub)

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
cd pa/textbooks/what-if
latexmk -r ../../latexmkrc wi-screen.tex
```

`wi-screen.tex` ਨਾਲ ਸਕ੍ਰੀਨ ਵਾਲੀ ਰੰਗਦਾਰ ਕਿਤਾਬ ਬਣਦੀ ਹੈ, `wi-print.tex` ਨਾਲ ਛਪਾਈ ਵਾਲੀ ਕਾਲੀ-ਚਿੱਟੀ ਕਿਤਾਬ।

ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ, ਅਤੇ ਕਿਸੇ ਇਨਸਾਨ ਨੇ ਇਸਨੂੰ ਨਹੀਂ ਜਾਂਚਿਆ। ਕਿਸ ਨੇ ਕੀ ਕੀਤਾ, ਇਹ [ਮੁੱਖ ਪੰਨੇ](https://github.com/KokunoYumeto/OpenLogic-pa-Guru-IN) 'ਤੇ ਲਿਖਿਆ ਹੈ।

ਲਾਇਸੰਸ: [ਕ੍ਰੀਏਟਿਵ ਕਾਮਨਜ਼ ਐਟਰੀਬਿਊਸ਼ਨ 4.0 ਇੰਟਰਨੈਸ਼ਨਲ](https://creativecommons.org/licenses/by/4.0/)। ਅੰਗਰੇਜ਼ੀ ਕਿਤਾਬ 'ਤੇ ਵੀ ਇਹੀ ਲਾਇਸੰਸ ਹੈ। ਕਵਰ ਅਤੇ ਕਿਤਾਬ ਦੇ ਅੰਦਰਲੇ ਚਿੱਤਰ [ਮੈਥਿਊ ਲੀਡਬੀਟਰ](http://mattleadbeater.com) ਨੇ ਬਣਾਏ ਹਨ (CC BY-NC 4.0); ਫ਼ੋਟੋਆਂ ਦੀਆਂ ਆਪਣੀਆਂ ਸ਼ਰਤਾਂ ਹਨ, ਜੋ ਕਿਤਾਬ ਦੇ ਅਖੀਰ ਵਿੱਚ ਲਿਖੀਆਂ ਹਨ।

---
title: 'ਜੇ ਇੰਝ ਹੁੰਦਾ ਤਾਂ? ਗ਼ੈਰ-ਕਲਾਸੀਕਲ ਤਰਕਾਂ ਨਾਲ ਇੱਕ ਖੁੱਲ੍ਹੀ ਜਾਣ-ਪਛਾਣ'
lang: pa
author:
- Audrey Yap
- Richard Zach
- Open Logic Project
description: |
  ਔਡਰੀ ਯਾਪ ਅਤੇ ਰਿਚਰਡ ਜ਼ਾਕ ਦੀ ਕਿਤਾਬ What If?, ਪੰਜਾਬੀ ਵਿੱਚ। ਅਨੁਵਾਦ AI ਨੇ ਕੀਤਾ ਹੈ। ਉਹਨਾਂ ਤਰਕਾਂ ਦੀ ਕਿਤਾਬ ਜੋ ਕਲਾਸੀਕਲ ਤਰਕ ਤੋਂ ਵੱਖਰਾ ਰਾਹ ਫੜਦੇ ਹਨ ਜਾਂ ਉਸ ਤੋਂ ਅੱਗੇ ਜਾਂਦੇ ਹਨ: ਕਈ ਮੁੱਲਾਂ ਵਾਲੇ ਤਰਕ, ਮੋਡੈਲਿਟੀ ਤਰਕ, ਤੱਥ-ਉਲਟ ਕਥਨਾਂ ਦੇ ਤਰਕ, ਇੰਟਿਊਸ਼ਨਿਸਟਿਕ ਤਰਕ ਅਤੇ ਸਵੈ-ਵਿਰੋਧ ਝੱਲਣ ਵਾਲੇ ਤਰਕ।
---

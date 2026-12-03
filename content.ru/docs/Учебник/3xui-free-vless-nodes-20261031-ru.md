---
title: "Бесплатные узлы VLESS для 3x-ui (последнее обновление 3 декабря 2026)"
description: "Анализ рисков бесплатных узлов VLESS, рекомендации по фильтрации и актуальный список узлов. Также включены рекомендуемые платные аэропорты с оплатой по трафику для долгосрочного использования."
keywords:
  - бесплатные узлы VLESS
  - бесплатные узлы 3x-ui
  - раздача узлов VLESS
  - риски бесплатного прокси
  - рекомендация аэропортов
  - аэропорт с оплатой по трафику
weight: 10
---

# Бесплатные узлы VLESS для 3x-ui (последнее обновление 3 декабря 2026)

## 1. Можно ли использовать бесплатные узлы VLESS?

| Риск | Конкретное проявление | Степень серьёзности |
| --- | --- | --- |
| Утечка конфиденциальности | Оператор может записывать IP подключения, время, целевой домен и другие метаданные | Высокая |
| Мониторинг трафика | Оператор может наблюдать незашифрованные сетевые коммуникации | Высокая |
| Вредоносный DNS | Домены могут разрешаться на фишинговые или вредоносные сайты | Высокая |
| Атака «человек посередине» | Небезопасная конфигурация TLS может привести к перехвату или изменению трафика | Высокая |
| Внезапный отказ узла | Бесплатные узлы часто меняют IP, порт или пароль | Средняя |
| Безопасность аккаунта | Могут заманивать на поддельные сайты и просить ввести логин/пароль | Высокая |
| Нестабильные линии | Перегрузка, ограничение скорости и обрывы в часы пик | Средняя |

**Особое напоминание:**

То, что VLESS использует шифрование, **не означает**, что операторы бесплатных узлов не могут наблюдать за вашей сетевой активностью.

Например:

- Конкретное содержимое страниц HTTPS-сайтов обычно защищено TLS.
- Оператор узла всё равно может видеть время подключения, объём трафика, целевой IP и другую информацию.
- Если DNS не зашифрован должным образом, запросы доменов также могут быть раскрыты.
- Открытый HTTP-трафик может быть напрямую прочитан или изменён.

## 2. Как следует фильтровать бесплатные узлы VLESS?

Рекомендуется проверять как минимум следующие пункты:

| Параметр проверки | Рекомендация |
| --- | --- |
| security | Обязательно TLS или Reality |
| TLS-сертификат | Нормальная проверка, не пропускать проверку |
| allowInsecure | Должно быть false |
| Источник узла | Предпочитать проекты с историей обслуживания |
| DNS | Использовать доверенный зашифрованный DNS |
| Клиент | Использовать официальный Shadowrocket |
| Права | Не устанавливать неизвестные сертификаты или профили конфигурации, требуемые провайдером узла |

**Особые замечания:**

Не считайте узел безопасным только потому, что он подключается.  
Также не устанавливайте корневые сертификаты, неизвестные VPN-конфигурации или профили управления мобильными устройствами, которые требуют провайдеры бесплатных узлов.

Следующие узлы собраны из интернета. Используйте их с осторожностью:

```text
vmess://ew0KICAidiI6ICIyIiwNCiAgInBzIjogIlx1RDgzQ1x1RERGOFx1RDgzQ1x1RERFQyBTR+aWsOWKoOWdoSIsDQogICJhZGQiOiAiMjAwMTpiYzg6MzJkNzoyMjU6OjMiLA0KICAicG9ydCI6ICI1NTAwOSIsDQogICJpZCI6ICJjZDgwZDBhNC1hOGVmLTQ0OTItYjk1Ni1kYTgyYTZjZWNhZjkiLA0KICAiYWlkIjogIjAiLA0KICAic2N5IjogImF1dG8iLA0KICAibmV0IjogIndzIiwNCiAgInR5cGUiOiAibm9uZSIsDQogICJob3N0IjogIiIsDQogICJwYXRoIjogIi8wek5XNTZzRiIsDQogICJ0bHMiOiAiIiwNCiAgInNuaSI6ICIiLA0KICAiYWxwbiI6ICIiLA0KICAiZnAiOiAiIiwNCiAgImluc2VjdXJlIjogIjAiLA0KICAidmNuIjogIiIsDQogICJwY3MiOiAiIg0KfQ==
vless://9977ba41-b6aa-4033-9492-2f6abfcade31@206.223.249.90:33891?encryption=none&flow=xtls-rprx-vision&security=reality&sni=browser.yandex.com&fp=chrome&pbk=fj5f0rWTOAgd2gqCCWgag3oAGwb6MCef3OFNdnQLWW8&sid=f5bc6788&spx=%2Fapi&type=tcp&headerType=none#%F0%9F%87%B0%F0%9F%87%BFKZ%E5%93%88%E8%90%A8%E5%85%8B%E6%96%AF%E5%9D%A6%E4%B8%A8yoyapai.com
vless://55a5044d-5b35-405f-971c-ea7aacaafcb4@185.137.157.72:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.nvidia.com&fp=chrome&pbk=z6_OFl0jskilOOxkQcUcdQOCS4-LVndwFF9i7kIOPzg&sid=d23753491eefde7e&type=tcp&headerType=none&host=www.nvidia.com#%F0%9F%87%B7%F0%9F%87%B4%E7%BE%85%E9%A6%AC%E5%B0%BC%E4%BA%9E%E4%B8%A8yoyapai.com
ss://YWVzLTI1Ni1nY206N2UxZGQ0YzU1YmY4NWRhNQ@212.192.13.91:30129?#%F0%9F%87%B7%F0%9F%87%BA%20RU%E4%BF%84%E7%BE%85%E6%96%AF%E4%B8%A8yoyapai.com
vless://3e7cede4-721a-4807-b0a2-5fe6586af907@45.194.10.217:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=storage.yandex.net&fp=firefox&pbk=L3X1eh1Jq_6PKJ6LlwjgiWq0XNaDOqCVKgIElJ5nkVA&sid=2cfb5a0ae8ab0cb0&type=tcp&headerType=none#%F0%9F%87%B1%F0%9F%87%B9LT%E7%AB%8B%E9%99%B6%E5%AE%9B%E4%B8%A8yoyapai.com
vless://7f89560c-b9f0-4c56-b3e0-1b1bdafe0b08@45.195.137.109:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=storage.yandex.net&fp=chrome&pbk=IdqrygjwHBEMCOamBl7a504TVk6uMAtTRj0xLWcFcxY&sid=e3d38cee79d4f94c&type=tcp&headerType=none#%F0%9F%87%A8%F0%9F%87%ADCH%E7%91%9E%E5%A3%AB%E4%B8%A8yoyapai.com
vless://12e35bfe-1e79-4cf1-8a8e-22a242e97408@64.176.62.54:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.amazon.com&fp=chrome&pbk=d1LjsQHtTCj7kHx2LHFisVDPc_xOtKnugy5YRFKXqUs&sid=39&spx=%2FKGzzROSyLM9Q6SK&type=tcp&headerType=none#JP%E6%97%A5%E6%9C%AC%E4%B8%A8yoyapai.com
vless://5dc56757-458e-4df2-9e71-2a14ce47e8af@217.60.193.4:443?encryption=none&security=tls&sni=ddc-akn.astralweb.tech&fp=chrome&type=tcp&headerType=none#%F0%9F%87%A6%F0%9F%87%AA_%E9%98%BF%E6%8B%89%E4%BC%AF%E8%81%94%E5%90%88%E9%85%8B%E9%95%BF%E5%9B%BD%E4%B8%A8yoyapai.com
vless://5d577f62-28a8-4b7e-9441-9307b6132065@2.27.56.216:443?encryption=none&security=reality&sni=sun10-67.vkuserphoto.ru&fp=safari&pbk=8R416wHsKA_fipQLIw2gceCaTTBJIZRMwGjNTURAx3I&sid=ad55857184e91aad&type=xhttp&path=%2Fapi%2Fv1%2Fevents&mode=auto#%F0%9F%87%B8%F0%9F%87%AE%E6%96%AF%E6%B4%9B%E6%96%87%E5%B0%BC%E4%BA%9A%E4%B8%A8yoyapai.com
trojan://humanity@104.18.152.208:443?security=tls&sni=www.ignitelimit.com&fp=chrome&type=ws&path=%2Fassignment#%F0%9F%87%A8%F0%9F%87%A6CA%E5%8A%A0%E6%8B%BF%E5%A4%A7%E4%B8%A8yoyapai.com
```

## 3. Использование прокси-сервисов аэропортов

Следующие аэропорты работают по модели оплаты за трафик. На сайтах есть инструкции по использованию и установке программного обеспечения.  
После покупки трафика ограничение по времени отсутствует — трафик действует до полного исчерпания.  
Если сайт становится недоступен, значит он заблокирован — переходите на другой.

| Название | Цена | Трафик | Узлы |
| :--- | :--- | :--- | :--- |
| [魔戒](https://1.jnk.ink/L4q20S) | 1 юань | 1 ГБ | 30 |
| [网际快车](https://1.jnk.ink/ad2RVl) | 7 юаней | 20 ГБ | 54 |
| [牛逼](https://1.jnk.ink/LYet7x) | 14 юаней | 200 ГБ | 31 |
| [飞鸟](https://1.jnk.ink/i7OhaC) | 10 юаней | 200 ГБ | 25 |
| [happy猫](https://1.jnk.ink/5KiTxY) | 20 юаней | 200 ГБ | 27 |
| [农夫山泉](https://1.jnk.ink/i1fXTMYk) | 45 юаней | 200 ГБ | 40 |
| [宝贝云](https://1.jnk.ink/xxPwfy) | 55 юаней | 600 ГБ | 64 |
| [飞兔](https://1.jnk.ink/bbXkiN) | 30 юаней | 100 ГБ | 80 |
| [fscloud](https://1.jnk.ink/nKXcqQ) | 14 юаней/год | 100 ГБ/мес | 30 |
| [冲上云霄](https://1.jnk.ink/gXM8T) | 7 юаней/мес | 50 ГБ | 28 |

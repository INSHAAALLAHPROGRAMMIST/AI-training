# AI-training

Sun’iy intellekt kursi (AI University, 2024-aprel) amaliy işi: bank mijozlari ma’lumotlari bölyiça **mijoz muddatli omonatga (term deposit) yozilarmi** degan savolga tayyorlanış.

## Ma’lumot

| Fayl | Mazmuni |
|---|---|
| `Train.csv` | O‘qitiş to‘plami, 31 647 qator; oxirgi ustun `term_deposit_subscribed` (0 yoki 1) |
| `Test.csv` | Sinov to‘plami, 13 564 qator, javob ustuni yöq |
| `Untitled1.ipynb` | Google Colab daftari |

Ustunlar: mijoz yoşi, kasbi (`job_type`), oilaviy ahvoli, ta’limi, qarz va kredit holati, balans, bog‘lanış usuli va davomiyligi, oldingi kampaniyalar natijasi.

## Daftarda nima bor

1. `Train.csv`ni yuklaş, `describe()`, `info()`, gistogrammalar.
2. `ydata_profiling` bilan avtomatik hisobot.
3. Kategoriyali ustun (`job_type`)ni raqamga çevirişning boşlanişi (`OrdinalEncoder`).

Model o‘qitiş va baholaş bosqiçi hali yöq: daftar ma’lumotni tuşunişda to‘xtagan.

## Oçiş

Daftar boşidagi «Open in Colab» tugmasi orqali Colab’da oçiladi. `Train.csv` Colab’ga yuklanişi kerak (daftar uni `/content/Train.csv` yölidan öqiydi).

## Yangi loyihalar

Bu repo 2024-yildagi kurs işi, uzoq vaqt yangilanmagan. Hozirgi loyihalarim: [profil sahifasi](https://github.com/INSHAAALLAHPROGRAMMIST) va [asqotar.uz](https://asqotar.uz).

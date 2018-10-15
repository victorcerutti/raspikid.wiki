# Error with filenames
If your filename are utf-8 and it's still have issue with accents, check
[https://blog.hbis.fr/2010/08/30/macox-utf8_filenames_normalization/](https://blog.hbis.fr/2010/08/30/macox-utf8_filenames_normalization/)

Ex: `convmv -r -i -f utf8 -t utf8 --nfc --notest .`
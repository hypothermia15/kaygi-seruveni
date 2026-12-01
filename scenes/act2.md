# act2

`SceneSetup.act2();`

{{if _.badnews && !_.factcheck}}
(#act2-preamble-news1)
{{/if}}

{{if _.badnews && _.factcheck}}
(#act2-preamble-news2)
{{/if}}

{{if _.catmilk}}
(#act2-preamble-cat)
{{/if}}

(#act2-preamble-tinder)


# act2-preamble-news1

```
publish("act2",["dee",3]);
```

s: Peki bir yerlerde yaşanan o korkunç olayla ilgili "haberi" *gördün* mü?

```
publish("act2",["dee",2]);
publish("act2",["party_hong","next"]);
```

h2: m-merhaba...

```
publish("act2",["party_hunter",1]);
publish("act2",["party_hong","next"]);
publish("act2",["dum",3]);
```

a: Haberlerden nefret ediyorum ya. Hepsi sansasyon ve tık tuzağı.

```
publish("act2",["dum",2]);
publish("act2",["party_hong","next"]);
```

h2: g... güzel parti...

```
publish("act2",["party_hong","next"]);
publish("act2",["party_hunter",0]);
publish("act2",["dee",1]);
```

s: Doğru ama adamlar sadece etkileşim kovalıyor. *Asıl* sorun o tık tuzaklarına tıklayanlarda.

```
publish("act2",["dee",3]);
```

s: Kim berbat bir haberi retweetleyip bütün arkadaşlarının moralini bozar ki?

```
publish("act2",["party_hunter",1]);
publish("act2",["dee",2]);
publish("act2",["dum",3]);
```

a: Of, sorma ya!

(#act2-preamble-end)


# act2-preamble-news2

```
publish("act2",["dee",3]);
```

s: Peki o viral olan "haberi" *gördün* mü?

```
publish("act2",["dee",2]);
publish("act2",["party_hong","next"]);
```

h2: m-merhaba...

```
publish("act2",["party_hunter",1]);
publish("act2",["party_hong","next"]);
publish("act2",["dum",3]);
```

a: Evet, tamamen uydurma. Kim buna kanıp retweetler ki?

```
publish("act2",["dum",2]);
publish("act2",["party_hong","next"]);
```

h2: g... güzel parti...

```
publish("act2",["party_hong","next"]);
publish("act2",["party_hunter",0]);
publish("act2",["dee",3]);
```

s: Cidden ya. Yani, alo, önce Google'ı açıp bir doğrulasanıza?

```
publish("act2",["party_hunter",1]);
publish("act2",["dee",2]);
publish("act2",["dum",3]);
```

a: Of, sorma ya!

(#act2-preamble-end)


# act2-preamble-cat

```
publish("act2",["dee",3]);
```

s: Dediğim gibi, Mizah Endüstriyel Kompleksi kedileri sömürüyor.

```
publish("act2",["dee",2]);
publish("act2",["party_hong","next"]);
```

h2: m-merhaba...

```
publish("act2",["party_hunter",1]);
publish("act2",["party_hong","next"]);
publish("act2",["dum",1]);
```

a: Bu tezini biraz açsana.

```
publish("act2",["dum",0]);
publish("act2",["party_hong","next"]);
```

h2: g... güzel parti...

```
publish("act2",["party_hong","next"]);
publish("act2",["party_hunter",0]);
publish("act2",["dee",1]);
```

s: Dün birinin süt içen kedi GIF'i retweetlediğini gördüm.

```
publish("act2",["dee",3]);
```

s: O ^zıkkımı^ sindiremiyorlar bile! Kim böyle *hayvan istismarını* retweetler ki?

```
publish("act2",["party_hunter",1]);
publish("act2",["dee",2]);
publish("act2",["dum",3]);
```

a: Of, sorma ya!

(#act2-preamble-end)


# act2-preamble-tinder

```
publish("act2",["dee",1]);
```

s: Yani evet, bir daha hiç cevap vermedi!

```
publish("act2",["dee",0]);
publish("act2",["party_hong","next"]);
```

h2: m-merhaba...

```
publish("act2",["party_hunter",1]);
publish("act2",["party_hong","next"]);
publish("act2",["dum",1]);
```

a: İkiniz de Tinder'da eşleştiğiniz hâlde mi?

```
publish("act2",["dum",0]);
publish("act2",["party_hong","next"]);
```

h2: g... güzel parti...

```
publish("act2",["party_hong","next"]);
```

{{if _.serialkiller}}
(#act2-preamble-serialkiller)
{{/if}}

{{if _.hookuphole}}
(#act2-preamble-hookuphole)
{{/if}}

{{if _.pokemon}}
(#act2-preamble-pokemon)
{{/if}}

# act2-preamble-serialkiller

```
publish("act2",["party_hunter",0]);
publish("act2",["dee",3]);
```

s: Ne bileyim! Beni *seri katil* falan mı sandı acaba? Tam paranoyak.

```
publish("act2",["party_hunter",1]);
publish("act2",["dee",2]);
publish("act2",["dum",3]);
```

a: Of, sorma ya!

(#act2-preamble-end)


# act2-preamble-hookuphole

```
publish("act2",["party_hunter",0]);
publish("act2",["dee",3]);
```

s: Ne bileyim! Belki de günübirlik ilişkilerin kalplerindeki boşluğu dolduramayacağını sanıyorlardır?

s: Bu kadar tutucu olma! Önce zihnini aç, sonra gönlünü!

```
publish("act2",["party_hunter",1]);
publish("act2",["dee",2]);
publish("act2",["dum",3]);
```

a: Of, sorma ya!

(#act2-preamble-end)


# act2-preamble-pokemon

```
publish("act2",["party_hunter",0]);
publish("act2",["dee",3]);
```

s: Ne bileyim! Çok da havalı değildi ama iyi bir av olurdu!

```
publish("act2",["party_hunter",1]);
publish("act2",["dee",2]);
publish("act2",["dum",3]);
```

a: Hepsini Yakalamalı!™

(#act2-preamble-end)


# act2-preamble-end

```
Game.clearText();
publish("act2-out-1");
music(null, {fade:1});
```

(...3000)

```
music('battle', {volume:0.5});
publish("hp_show");
bb({body:"normal", mouth:"normal", eyes:"normal"});
```

n: İKİNCİ RAUNT: *DÖVÜŞ!*

[Eyvah, hepsi bizden nefret ediyor!](#act2a_social)

[Kızıla *dik dik* mi bakıyordun sen?](#act2a_perv)

[Hey, biraz hayatın anlamından konuşalım.](#act2a_meaning)

# act2a_social

`bb({eyes:"sad"})`

b: Böyle üzgün bir kütle gibi durup partinin havasını söndürüyoruz!

`bb({eyes:"shock", body:"two_up"})`

b: Güzelim ortamı öldürüyoruz! Birinci dereceden ortam cinayeti işliyoruz!

`bb({eyes:"normal", body:"normal"})`

b: İnsan, *hemen* buradan gitmeliyiz yoksa--

```
_.a2_first_danger = 'social';
_.a2_attack_1 = "alone";
```

(#act2b)

# act2a_perv

`bb({eyes:"suspect"})`

b: Bizden daha çekiciler, yani onlara *baksak* bile--

`bb({eyes:"shock", body:"two_up"})`

b: SAPKINIZ DEMEKTİR

`bb({body:"normal"})`

b: Ürkütücü, kötü, çok kötü, berbat birer sap--

```
_.a2_first_danger = 'perv';
_.a2_attack_1 = "bad";
```

(#act2b)

# act2a_meaning

`bb({body:"one_up", eyes:"normal_r"})`

b: Her şeyin sonunda, gerçekten önemli olan ne yapabiliriz ki? 

`bb({body:"normal", eyes:"sad"})`

b: İnsanlığa katkı mı? Tüm büyük eserler Ozymandias gibi çürür. Aşk mı? Ölüm er geç ayırır.

`bb({eyes:"sad_r"})`

b: Ve etrafta ne çok ölüm var! *Biz* öleceğiz. *Sevdiklerimiz* ölecek.

`bb({eyes:"shock", body:"two_up"})`

b: Hatta Termodinamiğin İkinci Yasası'na göre *evrenimiz* bile ölecek!

`bb({eyes:"suspect", body:"normal"})`

b: Neymiş, "ölüm hayatın değerini bilmemizi sağlar"mış! Kölelik de özgürlüğü sevdiriyor diye iyi mi yani?!

`bb({body:"one_up"})`

b: Neymiş, "kendi anlamını kendin yarat"mış! Tarikatçılarla komplo teorisyenleri de aynısını yapıyor!

`bb({eyes:"shock", body:"two_up"})`

b: Hayat anlamsız, ölüm anlamsız, *anlamın* kendisi bile anlamsız! Ölümlü bir ruh ne yapsın ki--

```
_.a2_first_danger = 'meaning';
_.a2_attack_1 = "bad";
```

(#act2b)

# act2b

`bb({eyes:"normal", mouth:"normal", body:"normal", MOUTH_LOCK:true})`

b: ...

`bb({eyes:"suspect"})`

b: Şey... beni duyabiliyor musun, insan?

`bb({eyes:"normal", MOUTH_LOCK:true})`

b: ...

`bb({eyes:"shock", mouth:"small_talk", body:"chest", MOUTH_LOCK:true})`

b: *HIIH!*

`bb({mouth:"small_talk"})`

b: SENİ ŞU KONUDA UYARMALIYIM...

[Aynı tehlikenin *daha fazlası*!](#act2b_louder)

{{if _.a2_first_danger=="social"}}
[*Farklı* bir sosyal tehlike!](#act2b_different_social)
{{/if}}

{{if _.a2_first_danger=="perv" || _.a2_first_danger=="meaning"}}
[*Farklı* bir ahlaki tehlike!](#act2b_different_moral)
{{/if}}

[Tehlikeyi görmezden geliyorsun! Bu çok tehlikeli!](#act2b_ignore)

# act2b_louder

`_.a2_first_choice = "louder"`

{{if _.a2_first_danger=="social"}}
(#act2b_louder_social)
{{/if}}

{{if _.a2_first_danger=="perv"}}
(#act2b_louder_perv)
{{/if}}

{{if _.a2_first_danger=="meaning"}}
(#act2b_louder_meaning)
{{/if}}

# act2b_louder_social

`bb({eyes:"shock", body:"two_up", mouth:"normal"})`

b: DUYGULAR BULAŞICIDIR! HEMEN GİTMEZSEN HERKESE RUHSAL SORUNLARINI BULAŞTIRACAKSIN!

b: Ölümcül bir ÜZGÜN KÜTLE SENDROMU salgını başlatacaksın!

`bb({eyes:"suspect", body:"normal", mouth:"normal"})`

b: Buradan çıkıp sonsuza dek küçük bir odada Netflix ve yemek siparişiyle karantinaya girmeliyiz!

```
_.a2_second_danger = 'netflix';
_.a2_attack_2 = "alone";
_.a2_hoodie_callback = "karantina";
```

(#act2c)

# act2b_louder_perv

`bb({eyes:"suspect", body:"two_up", mouth:"normal"})`

b: SAPKINLIK YAPMA. YASALARA AYKIRI!

`bb({eyes:"judge", body:"judge_1", mouth:"normal"})`

(...201)

```
bb({body:"judge_2"}, 0);
sfx("gravel");
```

(...168)

`bb({body:"judge_1"}, 0)`

(...168)

`bb({body:"judge_2"}, 0)`

(...168)

`bb({body:"judge_1"}, 0)`

(...501)

b: Sapkınlık Yasası, Madde 74.5: (1) Şu (a) kaslı omuzlara (b) biçimli hatlara bakan her şahıs, bundan böyle

`bb({eyes:"shock", body:"two_up", mouth:"normal"})`

b: "İĞRENÇ, BERBAT BİR SAPIK" olarak anılacaktır

```
_.a2_second_danger = 'law';
_.a2_attack_2 = "bad";
_.a2_hoodie_callback = "yasalar";
```

(#act2c)

# act2b_louder_meaning

`bb({body:"two_up", mouth:"normal", eyes:"shock"})`

b: Aslında hayatta asil bir amaç bulsan bile her şeyi *yine* mahvedebilirsin!

`bb({body:"normal", mouth:"normal", eyes:"normal"})`

b: Alfred Nobel dünya barışını ve kültürlerin anlaşmasını istiyordu. Bu yüzden seyahati kolaylaştırmaya karar verdi.

`bb({eyes:"normal_r"})`

b: Tren tünellerini ucuza açmanın bir yolunu aradı. Böylece "dinamit" denen yeni bir madde icat etti...

`bb({body:"one_up", eyes:"normal"})`

b: ve o dinamit Birinci Dünya Savaşı'nda MİLYONLARCA İNSANI ÖLDÜRMEK için kullanıldı

`bb({body:"two_up", eyes:"shock"})`

b: BU KELEBEK ETKİSİ, İNSAN! ŞU AN KAZA ESERİ KAÇ KİŞİYİ ÖLDÜRÜYORSUN KİM BİLİR

```
_.a2_second_danger = 'butterfly';
_.a2_attack_2 = "bad";
_.a2_hoodie_callback = "Birinci Dünya Savaşı";
```

(#act2c)

# act2b_different_social

`_.a2_first_choice = "different"`

`bb({eyes:"normal_r", body:"point", mouth:"normal"})`

b: Aslında kimsenin seni sevmemesinden daha kötü ne var biliyor musun? *Herkesin* seni sevmesi.

`bb({body:"one_up", eyes:"suspect", mouth:"normal"})`

b: Yani şu haz peşindeki parti müptelalarından birine dönüşmek.

`bb({body:"normal", mouth:"small"})`

b: Sadece yüzeysel hâlini tanıyan yüzeysel arkadaşlarla sığ bir hayat!

`bb({body:"two_up", eyes:"shock", mouth:"normal"})`

b: İnsan, bizi de kendilerine çevirmeden şu haz zombilerinden kaçmalıyız!

```
_.a2_second_danger = 'zombies';
_.a2_attack_2 = "alone";
_.a2_hoodie_callback = "zombiler";
```

(#act2c)

# act2b_different_moral

`_.a2_first_choice = "different"`

`bb({body:"two_up", eyes:"shock", mouth:"normal"})`

b: *Şu anda* insanlar kıtlıkta ve soykırımlarda ölüyor, bizse burada parti yapıyoruz!

`bb({body:"point", eyes:"closed", mouth:"small"})`

b: Bilge bir kişi şöyle demiş: "Kötülüğün zaferi için tek gereken, iyi insanların hiçbir şey yapmamasıdır."

`bb({body:"two_up", eyes:"shock", mouth:"normal"})`

b: HİÇBİR ŞEY YAPMIYORUZ.

`bb({mouth:"small"})`

b: PARTİ YAPARAK *HİTLER*'E YARDIM EDİYORUZ.

```
_.a2_second_danger = 'hitler';
_.a2_attack_2 = "bad";
_.a2_hoodie_callback = "Hitler";
```

(#act2c)

# act2b_ignore

`_.a2_first_choice = "ignore"`

`bb({body:"normal", mouth:"normal", eyes:"suspect"})`

b: Karbonmonoksit dedektörünün pillerini çıkardın diye güvende olduğunu mu sanıyorsun?

`bb({eyes:"suspect_r"})`

b: Zehri koklamayacaksın bile! Önce bir uyku çökecek, sonra da--

`bb({body:"scream_c_1"})`

b: ÖLECEKSİİİİİİİİİİİİİİN

```
_.a2_second_danger = 'ignore';
_.a2_attack_2 = "harm";
_.a2_hoodie_callback = "karbonmonoksit";
```

(#act2c)

# act2c

```
hong({body:"ignore_sweat"});
bb({eyes:"normal", mouth:"normal", body:"normal", MOUTH_LOCK:true});
```

b: ...

`bb({eyes:"happy", mouth:"smile", body:"chest"})`

b: Oh çok şükür insan, galiba beni yine duyabiliyorsun!

`bb({eyes:"closed", body:"point"})`

b: SENİ ŞU KONUDA UYARACAĞIM...

{{if _.a2_first_choice=="louder"}}
[Aynı tehlikenin *daha da fazlası*!](#act2c_louder)
{{/if}}

{{if _.a2_first_choice!="louder"}}
[Aynı tehlikenin *daha fazlası*!](#act2c_louder)
{{/if}}

{{if _.a2_first_danger=="social"}}
[*Farklı* bir sosyal tehlike!](#act2c_different_social)
{{/if}}

{{if _.a2_first_danger=="perv" || _.a2_first_danger=="meaning"}}
[*Farklı* bir ahlaki tehlike!](#act2c_different_moral)
{{/if}}

[O kokteyli içmeden önce kontrol ettin mi?](#act2c_punch)

#act2c_louder

{{if _.a2_second_danger=="netflix"}}
(#act2c_louder_netflix)
{{/if}}

{{if _.a2_second_danger=="law"}}
(#act2c_louder_law)
{{/if}}

{{if _.a2_second_danger=="butterfly"}}
(#act2c_louder_butterfly)
{{/if}}

{{if _.a2_second_danger=="zombies"}}
(#act2c_louder_zombies)
{{/if}}

{{if _.a2_second_danger=="hitler"}}
(#act2c_louder_hitler)
{{/if}}

{{if _.a2_second_danger=="ignore"}}
(#act2c_louder_ignore)
{{/if}}

# act2c_louder_netflix

`bb({body:"normal", mouth:"normal", eyes:"shock"})`

b: Aslında Netflix ve yemek siparişi bile yeterince karantina sayılmaz! Kuryeye hâlâ bulaştırırız!

`bb({body:"one_up", mouth:"small"})`

b: Kanada'nın Yukon topraklarına taşınıp yemeklerimizi dronla getirtmeliyiz!

`bb({body:"two_up", mouth:"normal"})`

b: Sonra da o dronu ÜZGÜN KÜTLE MİKROPLARIMIZDAN arındırmak için sterilize etmeleri gerekir

`_.a2_attack_3 = "alone";`

`_.a2_hoodie_callback = "karantina";`

(#act2d)

# act2c_louder_law

`bb({eyes:"judge", body:"judge_1", mouth:"normal"})`

(...201)

```
bb({body:"judge_2"}, 0);
sfx("gravel");
```

(...168)

`bb({body:"judge_1"}, 0)`

(...168)

`bb({body:"judge_2"}, 0)`

(...168)

`bb({body:"judge_1"}, 0)`

(...501)

b: Bu İĞRENÇ, BERBAT SAPIK, Orta Çağ'daki o meydanlarda teşhir edilme düzeneklerinde 72 saat cezaya çarptırılır

b: tabii gizliden gizliye bundan *hoşlanmıyorsa*

`bb({body:"scream_a_1"})`

b: çünkü o İĞRENÇ, BERBAT BİR SAPIK

`_.a2_attack_3 = "bad";`

`_.a2_hoodie_callback = "yasalar";`

(#act2d)

# act2c_louder_butterfly

`bb({body:"normal", mouth:"small", eyes:"suspect"})`

b: KELEBEK ETKİSİ! Doğada çözünmeyen plastik bardak mı kullanıyorsun?

`bb({body:"two_up", mouth:"normal", eyes:"shock"})`

b: PAT, ÇÖPLÜK ZEHİR SIZDIRIR VE BİR ÇOCUK ÖLÜR

`bb({body:"normal", mouth:"small", eyes:"suspect"})`

b: Terliyorsun ve kalbin küt küt mü atıyor?

`bb({body:"scream_a_1"})`

b: PAT, SAĞLIK SİSTEMİNİ İFLAS ETTİRİRSİN VE MİLYONLAR ÖLÜR

`_.a2_attack_3 = "bad";`

`_.a2_hoodie_callback = "kelebek etkisi";`

(#act2d)

# act2c_louder_zombies

`bb({body:"normal", mouth:"small", eyes:"angry"})`

b: Bu haz zombileri sendeleyerek sana doğru gelip mırıldanacak:

`bb({body:"normal", mouth:"normal", eyes:"shock"})`

b: BEĞENİİİ. BEĞENİİİİİİ.

`bb({body:"scream_a_1"})`

b: Sonra seni ISIRIP BEYİNSİZ BİR KANKAYA ya da DÜŞÜNCESİZ BİR GÖSTERİŞ BUDALASINA çevirecekler!

`_.a2_attack_3 = "bad";`

`_.a2_hoodie_callback = "zombiler";`

(#act2d)

# act2c_louder_hitler

`bb({body:"scream_a_1"})`

b: NAZİLER ŞU AN SOKAKLARDA KAZ ADIMI YÜRÜYÜŞE GEÇTİ

`bb({body:"one_up", mouth:"smile", eyes:"happy"})`

b: Diyorlar ki, *iyi ki o 'iyi insanlar' 'dinlenme' ve 'öz bakım' diye gevşedi!*

`bb({body:"point", mouth:"smile", eyes:"happy_r"})`

b: *Artık karanlık planlarımız tam vaktinde, kusursuzca işleyebilir!*

`_.a2_attack_3 = "bad";`

`_.a2_hoodie_callback = "Hitler";`

(#act2d)

# act2c_louder_ignore

`bb({body:"normal", mouth:"normal", eyes:"normal_r"})`

b: Düşününce, bu binada karbonmonoksit dedektörü *var mı* biliyor muyuz ki?!

`bb({body:"two_up", mouth:"small", eyes:"normal"})`

b: Ya hepimiz *ŞU AN* zehirleniyorsak?!

`bb({body:"scream_a_1"})`

b: ÖLÜMÜN GELDİĞİNİ GÖRMEZDİK BİLE. SONSUZA DEK VAR OLMAKTAN ÇIKAR GİDER--

`_.a2_attack_3 = "harm";`

`_.a2_hoodie_callback = "karbonmonoksit";`

(#act2d)

# act2c_different_social

`bb({body:"normal", mouth:"normal", eyes:"sad"})`

b: Ya *temelden* sevilmeye ya da birini sevmeye *elverişsizsek*?

`bb({body:"normal", mouth:"small", eyes:"sad_r"})`

b: Ya çok uzun zaman önce içimizde bir şey geri dönülmez biçimde kırıldıysa? Ya da en başından beri hiç var olmadıysa?

`bb({body:"scream_a_1"})`

b: AHH BOZUĞUZ BİZ! ÇOK BOZUĞUZ ÇOK BOZUĞUZ ÇOK BOZU--

`_.a2_attack_3 = "alone";`

(#act2d)

# act2c_different_moral

`bb({body:"normal", mouth:"normal", eyes:"normal"})`

b: Ya *özümüzde çürümüşsek?*

`bb({body:"one_up", eyes:"sad"})`

b: Başkalarının içinde iyilik yapma isteği var, bizse sırf suçluluk ya da utançtan "iyilik" yapıyoruz, o da yaparsak.

`bb({body:"normal", mouth:"small", eyes:"sad_r"})`

b: Ya doğamızda başkalarını incitmek varsa? Ya yakınlarımıza yük olmaktan *başka* bir şey olamıyorsak?

`bb({body:"scream_a_1"})`

b: AHH BOZUĞUZ BİZ! ÇOK BOZUĞUZ ÇOK BOZUĞUZ ÇOK BOZU--

`_.a2_attack_3 = "bad";`

(#act2d)

# act2c_punch

`bb({body:"normal", mouth:"normal", eyes:"normal"})`

b: Mantıksız davranmıyorum. İnsanlar kokteyl kâselerine *gerçekten* ilaç atıyor. Bu dünyada gerçekten olan bir şey.

`bb({eyes:"suspect"})`

b: İnsan, başın ağrıyor mu? Kolların bacakların pelte gibi mi? Galiba ölüyoruz.

`bb({body:"scream_a_1"})`

b: AHHH ÖLÜYORUZ! ÖLÜYORUZ ÖLÜYORUZ ÖLÜY--

`_.a2_attack_3 = "harm";`

`_.a2_hoodie_callback = "kokteyl kâseleri";`

(#act2d)

# act2d

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
hong({body:"attacked"});
attack("20p", _.a2_attack_1);
```

(...401)

```
hong({body:"attacked_2"});
attack("20p", _.a2_attack_2);
```

(...401)

```
hong({body:"attacked_3"});
attack("20p", _.a2_attack_3);
```

(...1001)

h: ^LAAAN^ET!

h: ^KAHR^OLASI ^LANET^ *^OLSUNNN^*

`bb({body:"two_up", mouth:"smile", eyes:"happy"});`

b: Yaşasın insan! Beni tekrar duyabildiğine çok sevindim!

`bb({body:"normal", mouth:"small", eyes:"sad"})`

b: Beni neden görmezden geliyordun?

`hong({body:"facepalm"})`

h: ^Lanet olsun^, tam bir mankafasın.

`hong({body:"facepalm_2"})`

h: Şu Kızılderili hikâyesini bilir misin?

h: "İçinde iki kurt vardır; biri umut, biri umutsuzluk. Hangisi kazanır? Beslediğin kurt."

```
hong({body:"facepalm_3"});
bb({eyes:"normal"});
```

h: Seni *aç bırakmaya* çalışıyordum, sadist ^baş belası^!

`hong({body:"smile", mouth:"smile"})`

h: Boş ver, onun yerine olumlu telkin yapacağım.

h: *Seviliyorum. İyiyim. Zekiyim. Güzelim. Özelim.*

`bb({eyes:"suspect"});`

[Vay canına, bu ne narsistlik böyle!](#act2d_narcissist)

[Olumlu telkinlerin *çürütüldüğünü* biliyorsun değil mi?](#act2d_disproven)

[ya rastgele hikâyeleri yerli halklara mal etme](#act2d_racist)

# act2d_disproven

`bb({body:"point", mouth:"normal", eyes:"closed"})`

b: Hatta öz saygısı düşük kişilerde bunlar resmen *ters tepiyor*! 

`bb({body:"one_up", mouth:"small", eyes:"normal"})`

b: İyi tasarlanmış bir çalışmaydı – randomize kontrollü deney, araştırmacı kimin hangi grupta olduğunu bilmiyordu.

`bb({body:"two_up", mouth:"small", eyes:"normal_r"})`

b: Sonuçlar: Öz saygın zaten düşükse, olumlu telkin tekrarlamak hiçbir şey söylememekten bile *daha kötü* hissettiriyor!

`bb({body:"point", mouth:"normal", eyes:"closed"})`

b: Wood 2009, Psychological Science. Google Akademik'ten arat bak, insan,

`bb({body:"scream_b_1"})`

b: SONRA DA BİLİM DIŞI YALAN HABER YAYMAYI BIRAK

```
hong({body:"attacked"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
attack("10p", "bad");
```

(...2500)

(#act2e)

# act2d_narcissist

`bb({body:"normal", mouth:"normal", eyes:"normal"})`

b: İnsanın gelişmesi için kendi kusurlarını alçakgönüllülükle görmesi *gerekir*!

`bb({body:"two_up", eyes:"suspect"})`

b: Küflü bir odaya oda spreyi sıkamazsın! Kusurlarını örtbas etmek uzun vadede seni daha da kötü yapar.

`bb({body:"chest", mouth:"smile", eyes:"closed"})`

b: Neyse ki sadık bekçi kurdun olarak seni kusurların konusunda uyarabilirim. Ve şu an sorun--

`bb({body:"scream_b_1"})`

b: HER ŞEY. HER ŞEY YANLIŞ

```
hong({body:"attacked"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
attack("10p", "bad");
```

(...2500)

(#act2e)

# act2d_racist

`bb({body:"normal", mouth:"normal", eyes:"suspect"})`

b: Amerikan yerlileri *gerçek insanlar*; fal kurabiyesi tavsiyelerini *egzotik* kılmak için adını anacağın "soylu vahşiler" değiller.

`bb({eyes:"suspect_r"})`

b: Bireyleri ve karmaşık kültürleri bir tebrik kartına indirgiyorsun! Bu "iyicil ırkçılık"! 

`bb({body:"scream_b_1"})`

b: IRKÇILIĞI KES SENİ KISIK GÖZLÜ KABA HERİF

```
hong({body:"attacked"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
attack("10p", "bad");
```

(...2500)

(#act2e)

# act2e

h: ^HAY KAHRETSİN^.

`hong({body:"yell", mouth:"yell"})`

h: Biliyor musun? Sen *mantıksızsın*.

h: Duyguların mantıksız olduğunu herkes bilir! Özellikle de korkunun!

`hong({body:"facepalm_2"})`

h: Apandisim ya da yirmilik dişlerim gibi işe yaramaz bir evrimsel artıksın!

`hong({body:"yell", mouth:"yell"})`

h: ^Lanet olsun^, şu kurt metaforu tamamen saçmalık! Kafamdaki bir avuç nörokimyasaldan ibaretsin.

`hong({body:"cross", mouth:"cross"})`

h: Öyleyse senin gibi değersiz, mantıksız, var bile olmayan bir ^zırvayı^ neden dinleyeyim ki?!

`bb({eyes:"sad", MOUTH_LOCK:true})`

b: ...

[Pes yani insan. Bu gerçekten çok kırıcı.](#act2e_hurtful)

[Ben bir duyguyum. Duygular geçerlidir.](#act2e_valid)

[İnsan, *ikimiz* de "sadece kimyasalız".](#act2e_rational)

# act2e_hurtful

`bb({body:"chest"})`

b: Senin bir *parçanım*, biliyorsun. Bunu söylediğinde *kendini* incitiyorsun.

`bb({body:"scream_a_1"})`

b: Neden kendine vuruyorsun, insan? KENDİNE VURMAYI KES.

```
music(null);
hong({body:"attacked"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
attack("10p", "harm");
```

(...2500)

(#act2f)

# act2e_rational

`bb({body:"normal", mouth:"normal", eyes:"normal_r"});`

b: En derin motivasyonların dopamin, en yoğun sevinçlerin serotonin.

`bb({body:"one_up"});`

b: Anıların sinaptik ağırlıklar, aklın ise hataya açık elektrik sinyalleri.

`bb({eyes:"normal", body:"normal"});`

b: Yani benim "sadece kimyasal" olmam *mantıksız* olduğum anlamına geliyorsa... *sen* de mantıksızsın!

`bb({body:"two_up", eyes:"shock"});`

b: Ve *ikimiz* de mantıksızsak, nasıl tatmin olup mutlu olacağımızı *asla* çözemeyiz!

`bb({body:"scream_a_1"})`

b: AHHH BOZUĞUZ BİZ! ÇOK BOZUĞUZ ÇOK BOZUĞUZ ÇOK BOZUĞUZ--

```
music(null);
hong({body:"attacked"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
attack("10p", "bad");
```

(...2500)

(#act2f)

# act2e_valid

`bb({body:"normal", mouth:"normal", eyes:"suspect"});`

b: Bir dakika... "duygular geçerlidir, hislerini her zaman kabul etmelisin" diyorlar.

`bb({eyes:"suspect_r"});`

b: Ama "duygular mantıksızdır, duygulara güvenilmez" de diyorlar.

`bb({eyes:"angry"});`

b: Vay canına, bunca zaman bize yalan söylemişler!

`bb({body:"scream_a_1"})`

b: KİŞİSEL GELİŞİM ENDÜSTRİSİNE BAĞIMLI OLALIM DİYE BİZE ÇELİŞKİLER YUTTURUYORLAR

```
music(null);
hong({body:"attacked"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
attack("10p", "harm");
```

(...2500)

(#act2f)

# act2f

`hong({body:"defeated", MOUTH_LOCK:true});`

h: ...

h: Bundan nefret ediyorum. Allah'ım öyle çok acıtıyor ki *nefret* ediyorum.

h: Seni yatıştıramıyorum. Görmezden gelemiyorum. Seninle savaşamıyorum. 

`bb({eyes:"suspect"});`

h: Ne yaparsam yapayım, senden kurtulamıyorum bi--

`bb({body:"cry_1"});`

b: Belki de BENDEN KURTULMAN *GEREKMİYORDUR*.

`bb({body:"cry_2"});`

b: Sence *ben* ne hissediyorum, insan?!

`bb({body:"cry_4", mouth:"cry", eyes:"cry"})`

b: Senin bekçi köpeğin olmak için elimden geleni yapıyorum ama sen beni hâlâ Koca Kötü Kurt sanıyorsun!

b: Bu yüzden seni tehlikeye karşı uyarmak için *daha da* çok çabalıyorum! *Daha fazla* tehlike! *Farklı* tehlike!

`bb({eyes:"cry_2"})`

b: Ama seni korumak için ne kadar çabalarsam çabalayayım, beni *hâlâ* düşmanın sanıyorsun!

`bb({body:"cry_5"});`

b: Neyi yanlış yapıyorum?!

`bb({body:"cry_2"});`

b: İşimde berbat olduğumu *biliyorum*. Ama *uğraşıyorum*, insan!

`bb({body:"cry_3"});`

b: ...uğraşıyorum.

`bb({body:"cry_6", mouth:"right", eyes:"cry_r_1"});`

b: Uyarılarıma kulak asmak, bana hak vermek, hatta beni *sevmek* bile zorunda değilsin.

`bb({eyes:"cry_r_2"});`

b: Ben sadece... tek istediğim bana karşı biraz sabırlı olman.

`bb({eyes:"cry_r_3"});`

b: Tek istediğim, arkanı dönüp gitmek yerine bir süre benimle oturman ve--

```
bb({eyes:"cry_r_4"});
hong({body:"listen"});
```

r: Hey.

```
hong({body:"look"});
Game.clearText();
publish("act2-in-2");
publish("hp_hide");
music('party1', {volume:0.4, fade:2});
```

(...2000)

```
publish("act2",["party_hunter",2]);
Game.WORDS_HEIGHT_BOTTOM = 230;
```

r: Görünüşe bakılırsa kendinle kavgaya tutuşmuşsun, evlat.

```
publish("act2",["party_hunter",3]);
publish("act2",["party_hong",13]);
```

h2: O kadar belli oluyor muydu?

```
publish("act2",["party_hunter",4]);
publish("act2",["party_hong",14]);
```

r: Şey, kapüşonluna doğru {{_.a2_hoodie_callback}} falan diye mırıldanıyordun.

```
publish("act2",["party_hunter",13]);
publish("act2",["party_hong",15]);
sfx("rustle", {volume:0.6});
setTimeout(function(){
	publish("act2",["party_hong",16]);
	sfx("concrete_step3", {volume:0.6});
},401);
setTimeout(function(){
	publish("act2",["party_hong",17]);
	sfx("concrete_step4", {volume:0.6});
},801);
```

h2: of ya tam bir enkazım.

```
publish("act2",["party_hunter",7]);
publish("act2",["party_hong",18]);
sfx("squeak");
```

r: Hey. Yalnız değilsin, dostum. Kaygı çok yaygın.

```
publish("act2",["party_hunter",5]);
publish("act2",["party_hong",19]);
```

{{if _.act1_ending=="fight"}}
r: Hatta daha dün, kampüste birinin sinir krizi geçirip telefonunu parçaladığını duydum!
{{/if}}

{{if _.act1_ending=="flight"}}
r: Hatta daha dün, birinin toplum içinde armadillo gibi top olup ağladığını duydum!
{{/if}}

```
publish("act2",["party_hunter",2]);
```

r: Dinle: Kafanda o hayvanı taşımanın nasıl bir şey olduğunu bilirim.

```
publish("act2",["party_hunter",8]);
```

r: *Hepimiz* taşırız. Bu partileri her hafta sonu o yüzden veriyorum zaten; dertleri, o hayvanı unutalım diye.

```
publish("act2",["party_hunter",9]);
publish("act2",["party_hong",20]);
```

h2: ama kaygım...

```
publish("act2",["party_hunter",2]);
publish("act2",["party_hong",21]);
```

r: Merak etme, evlat. Ben de eskiden senin gibiydim. Ama sonra o olumsuz sesi sonsuza dek susturmanın küçük bir yolunu buldum...

```
publish("act2",["party_hunter",3]);
Game.clearText();
music(null, {fade:1});
```

(...2001)

```
publish("act2",["party_hunter",10]);
publish("act2",["party_hong",22]);
sfx("rustle");
```

(...2501)

```
publish("act2",["party_hunter",10]);
publish("act2",["party_hong",23]);
sfx("rustle2");
```

(...1001)

```
publish("act2",["party_hunter",11]);
```

r: Kendi özel karışımım. Yasal olan her şeyden biraz daha... güçlüdür.

```
publish("act2",["party_hunter",12]);
publish("act2",["party_hong",24]);
```

r: Fondip yap bakalım, ^çömez^!

```
hong({body:"hold"});
bb({body:"normal", mouth:"small", eyes:"wat"});
Game.clearText();
Game.WORDS_HEIGHT_BOTTOM = -1;
publish("act2-out-3");
publish("hp_show");
```

(...3500)

[Aman Tanrım.](#act2g_1) `Game.OVERRIDE_CHOICE_LINE=true`

[Bu çok kötü bir başa çıkma yöntemi.](#act2g_2) `Game.OVERRIDE_CHOICE_LINE=true`

[Tanımadığın kişilerden içecek alma.](#act2g_3) `Game.OVERRIDE_CHOICE_LINE=true`

# act2g_1

b: A--

(#act2g)

# act2g_2

b: B--

(#act2g)

# act2g_3

b: T--

(#act2g)

# act2g

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("40p", "harm");
```

(...2000)

```
hong({body:"forward", mouth:"forward"});
bb({body:"frazzled", mouth:"frazzled", eyes:"frazzled"});
```

h: Mmm, ne enfes bir aroma!

h: "Kafanı sustur"un dolgun gövdeli tadı, ardında da hafiften "bir daha hiçbir şey hissetme" esintisi!

b: Bu hiç iyi değil, insan. Gerçekten, çok kötü.

[Bağımlılık *tam olarak* böyle başlıyor.](#act2h_opt1) `Game.OVERRIDE_CHOICE_LINE=true`

[Ev sahibinin ciddi sorunları olduğunu *biliyordum*!](#act2h_opt3) `Game.OVERRIDE_CHOICE_LINE=true`

[Ayrıca içine bir şey katmış olabilir!](#act2h_opt2) `Game.OVERRIDE_CHOICE_LINE=true`


# act2h_opt1

b: Bağımlılık *tam*--

(#act2h)

# act2h_opt2

b: Ayrıca içine bir--

(#act2h)

# act2h_opt3

b: Ev sahibinin cid--

(#act2h)

# act2h

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("40p", "harm");
```

(...2000)

```
hong({body:"back", mouth:"back"});
bb({body:"panicked", mouth:"panicked", eyes:"panicked"});
```

h: Hem lezzetli, *hem* terapiden ucuz!

b: İNSAN LÜTFEN DUR

h: Hehehe!

h: Peki sen bu konuda *ne* yapacaksın bakalım, ^ukala^?

b: Çok üzgünüm, insan.

b: ÖZEL SALDIRIMI kullanmak zorundayım

```
bb({body:"special_a"});
music('battle', {volume:0.5});
```

`Game.OVERRIDE_CHOICE_SPEAKER = "fear_harm"`

[](#act2h_attack) `_.SPECIAL_ATTACK="harm"; Game.OVERRIDE_CHOICE_LINE=true`

`Game.OVERRIDE_CHOICE_SPEAKER = "fear_alone"`

[](#act2h_attack) `_.SPECIAL_ATTACK="alone"; Game.OVERRIDE_CHOICE_LINE=true`

`Game.OVERRIDE_CHOICE_SPEAKER = "fear_bad"`

[](#act2h_attack) `_.SPECIAL_ATTACK="bad"; Game.OVERRIDE_CHOICE_LINE=true`

# act2h_attack

```
bb({body:"special_b_1"});
hong({body:"forward", mouth:"forward"});
sfx("charging");
```

h: Bu ^zırva^ da ne?

h: Bana daha fazla saçma *laf* geveleyip--

```
bb({body:"special_c"});
sfx("hadouken");
```

(...901)

(#act2i)

# act2i

```
publish("hide_tabs");
publish("show_special_attack");
Game.FORCE_CANT_SKIP = true;
music(null);
stopAllSounds();
```

(...5000)

```
publish("show_tabs");
hong({ body:"final", mouth:"final" });
bb({ body:"normal", mouth:"normal", eyes:"sad" });
attack("100p", _.SPECIAL_ATTACK);
Game.FORCE_CANT_SKIP = false;
setTimeout(function(){
	publish("remove_special_attack");
},30);
```

(...2500)

h: BU ^LANET ŞEY^ DE NEYDİ

b: Üzgünüm. Sana sonuçlarını göstermem gerekiyordu.

{{if _.SPECIAL_ATTACK=="harm"}}
h: KENDİ CESEDİMİ *GÖRDÜM*. GERÇEKTEN ÖLÜ OLMA HİSSİNİ *TATTIM*.
{{/if}}

{{if _.SPECIAL_ATTACK=="alone"}}
h: HERKESİN YÜZÜNDEKİ İĞRENMEYİ *GÖRDÜM*. SÖYLEDİKLERİ HER ŞEYİ *DUYDUM*.
{{/if}}

{{if _.SPECIAL_ATTACK=="bad"}}
h: KABURGALARIN ÇATIRTISINI *DUYDUM*. HAVADAKİ KANIN TADINI *ALDIM*.
{{/if}}

b: Özür dilerim, insan.

n: *İŞİNİ BİTİR*

[{SAVAŞ: Ev sahibine yumruk at.}](#act2j_fight) `Game.OVERRIDE_CHOICE_LINE=true`

[{KAÇ: Hemen buradan gidelim.}](#act2j_flight) `Game.OVERRIDE_CHOICE_LINE=true`

# act2j_fight

`bb({ eyes:"angry" });`

b: O psikopat senden faydalanıyordu.

b: Seni yozlaştırmaya, kendi gibi perişan etmeye çalışıyordu!

`bb({ body:"yell_angry_1" });`

b: Yumruğu çak şu herife! Bayılt şunu gitsin!

`bb({ body:"final_1" });`

b: YUMRUK AT YUMRUK AT YUMRUK AT YUMRUK AT YUMRUK AT YUMRUK AT YUMRUK AT YUMRUK A--

`_.a2_ending = "fight";`

(#act2k)

# act2j_flight

b: Bütün bu partidekilerin ciddi sorunları olduğunu *biliyordum*. Hepsi acılarını korkunç şeylerle uyuşturuyor!

`bb({ body:"yell_1" });`

b: Seni de aynısını yapman için kandırıyorlar! Seni bozuyorlar! Çıkmalıyız buradan!

`bb({ body:"final_1" });`

b: ÇIK BURADAN ÇIK BURADAN ÇIK BURADAN ÇIK BURADAN ÇIK BURADAN ÇIK BURADAN ÇIK BURAD--

`_.a2_ending = "flight";`

(#act2k)

# act2k

```
Game.clearText();
publish("act2-in-4");
publish("hp_hide");
music('party1', {volume:0.6, fade:1.5});
```

(...2001)

```
publish("act2",["party_hong",26]);
sfx("slide");
```

(...1001)

```
publish("act2",["party_hunter",14]);
Game.WORDS_HEIGHT_BOTTOM = 230;
```

r: İyi misin, evlat?

`publish("act2",["party_hunter",13]);`

{{if _.a2_ending=="fight"}}
(#act2k_fight)
{{/if}}

{{if _.a2_ending=="flight"}}
(#act2k_flight)
{{/if}}

# act2k_fight

```
Game.clearText();
publish("act2",["party_hunter",21]);
publish("act2",["party_hong",33]);
music(null);
sfx("hit");
```

(...1000)

```
sfx("record_scratch");
publish("act2",["party_hunter",22]);
publish("act2",["party_hong",34]);
publish("act2",["dee",6]);
publish("act2",["dum",6]);
```

r: S-sen...

```
publish("act2",["party_hunter",23]);
publish("act2",["party_hong",35]);
publish("act2",["dee",5]);
publish("act2",["dum",5]);
music('party1', {volume:0.6, fade:6});
```

r: *hırçınsın*.

r: Hoşuma gitti. Haftaya partime yine gel, tatlım.

```
publish("act2",["party_hunter",19]);
publish("act2",["party_hong",36]);
```

h2: tamam görüşürüz, ciao, adios, au revoir

r: Bugün içindeki hayvan kazanmış olabilir ama geri gel, sana daha da sert bir şeyler hazırlarım!

h2: sayōnara, auf wiedersehen, zài jiàn, shalom

r: Sen ve ben, evlat, o canavara gününü göstereceğiz!

(#act2k_end)

# act2k_flight

`publish("act2",["party_hong",36]);`

h2: tamam kusura bakma koşmam lazım

`publish("act2",["party_hunter",16]);`

r: ^Hay^ aksi. Bugün hayvan kazandı demek, ha?

`publish("act2",["party_hunter",15]);`

h2: yok yok, sadece, şey, maraton koşmam lazım. çok hızlı gitmeliyim.

`publish("act2",["party_hunter",19]);`

r: Haftaya partime yine gel, tatlım. Sana daha da sert bir şeyler hazırlarım.

h2: tamam sağ ol koşmam lazım koş koş koş

r: Sen ve ben, evlat, o canavara gününü göstereceğiz!

(#act2k_end)

# act2k_end

```
Game.clearText();
publish("act2-out-5");
publish("act2-outro", ["end1"]);
music("hum", {fade:2, volume:0.6});
Game.WORDS_HEIGHT_BOTTOM = -1;
```

(...2500)

```
publish("act2", ["act2_end",2]);
sfx("whoosh");
```

(...1000)

b: İnsan! İyi misin?!

```
publish("act2", ["act2_end","next"]);
```

b: Vay canına, *ucuz atlattık.* Gerçekten de--

```
Game.clearText();
publish("act2", ["act2_end","next"]);
music(null);
sfx("squeak");
```

(...1500)

```
publish("act2", ["act2_end","next"]);
sfx("hit");
```

(...1000)

h: Haftaya o partiye geri dönüyorum.

h: Bir dahaki sefere dövüştüğümüzde, seni sadece *yenmekle* kalmayacağım...

h: Seni *öldüreceğim*, ^kahrolası^.

```
Game.clearText();
publish("act2", ["act2_end","next"]);
sfx("concrete_step1");
````

(...901)

```
publish("act2", ["act2_end","next"]);
sfx("concrete_step2", {volume:0.8});
```

(...901)

```
publish("act2", ["act2_end","next"]);
sfx("concrete_step3", {volume:0.5});
```

(...901)

`sfx("concrete_step4", {volume:0.25});`

(...3000)

`_.INTERMISSION_STAGE = 2;`

(#intermission)
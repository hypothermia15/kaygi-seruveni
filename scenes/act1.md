# act1

```
SceneSetup.act1();
```

(...300)

n: VE BU DA İNSANIN KAYGISI

n: KAYGI _SENSİN_

{{if window.localStorage.continueChapter=="replay"}}
(#act1_replay)
{{/if}}

{{if window.localStorage.continueChapter!="replay"}}
(#act1_normal)
{{/if}}



# act1_replay

`hong({mouth:"0_neutral", eyes:"0_neutral"})`

h: Aa, hey! Yine buraya mı döndük?

`hong({eyes:"0_neutral"})`

n: GÖREVİN İNSANINI *TEHLİKEDEN* KORUMAK

`bb({eyes:"look", mouth:"small_lock"})`

n: ASLINDA BU OYUNU TEKRAR OYNAMAK ONU ŞU AN *TEHLİKEYE* ATIYOR

n: ÇABUK, ONU UYAR!

```
sfx("squeak");
bb({body:"squeeze_talk"});
hong({body:"0_squeeze"});
```

b: İnsan! Dinle, tehlikedeyiz! Oyuncu...

[...bize yine işkence edecek!](#act1_replay_torture)

[...alternatif son bulamayacak!](#act1_replay_alternate)

[...lüdonarratif uyumsuzluk yaşayacak!](#act1_replay_dissonance)

# act1_replay_torture

```
window.HACK_REPLAY = JSON.parse(localStorage.act4);
bb({body:"normal", mouth:"normal", eyes:"fear"});
hong({body:"0_sammich"});
```

{{if window.HACK_REPLAY.act1_ending=="fight"}}
b: Bizi top gibi kıvrılıp ağlatacaklar!
{{/if}}

{{if window.HACK_REPLAY.act1_ending=="flight"}}
b: Panik atağa yol açtığı için telefonunu yok ettirecekler!
{{/if}}

{{if window.HACK_REPLAY.a2_ending=="fight"}}
b: Parti sahibine yumruk *ATMAMAMIZI* sağlayacaklar!
{{/if}}

{{if window.HACK_REPLAY.a2_ending=="flight"}}
b: Duygudaş Anti-Kötü parti sahibine yumruk attıracaklar!
{{/if}}

{{if window.HACK_REPLAY.a3_ending=="jump"}}
h: Eh, en azından bu sefer çatıdan atlamaya--
{{/if}}

{{if window.HACK_REPLAY.a3_ending=="walkaway"}}
b: BİZİ ÇATIDAN ATLATACAKLAR.
{{/if}}

`bb({body:"fear"});`

b: BAŞIMIZA BİR SÜRÜ YENİ KORKUNÇ ŞEY GELECEK VE SONRA--

(#act1_replay_end)


#act1_replay_alternate

```
bb({body:"normal", mouth:"normal", eyes:"fear"});
hong({body:"0_sammich"});
```

h: Doğru, hikâyenin *bütünü* aynı ama her bölümün iki olası sonu var, üstelik bir sürü dallanan diyalog seçene--

`bb({body:"fear"});`

b: Oyuncu hayal kırıklığına uğrayacak, bu tarayıcı sekmesini kapatıp yazılımımızı silecek ve sonra--

(#act1_replay_end)


# act1_replay_dissonance

```
bb({body:"normal", mouth:"normal", eyes:"fear"});
hong({body:"0_sammich"});
```

h: Lüdo-ne uyumsuzluğu?

`bb({eyes:"normal"});`

b: Hikâyenin özü, korkunla sağlıklı bir iş birliği kurmayı *SEÇEBİLECEĞİNDİ*,

`bb({eyes:"normal_right"});`

b: Ama oyunu tekrar oynamak aynı hikâyeyi verecek; yani *SEÇİMLERİNİN* önemsiz olduğunu ima edecek,

`bb({eyes:"narrow_eyebrow"});`

b: Böylece oyunun mesajı ile mekanikleri arasında çelişki doğacak,

`bb({eyes:"fear"});`

b: Böylece bu anlatı evreninin dokusu çözülecek,

`bb({body:"fear"});`

b: Ve sonra--

(#act1_replay_end)


# act1_replay_end

`bb({body:"panic"})`

b: ÖLECEĞİİİİİİİİİİİİİİİİİZ

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
Game.clearText();
```

(...1001)

```
bb({body:"laugh"});
hong({body:"laugh"});
Game.clearText();
sfx("laugh");
```

(...5001)

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
hong({body:"0_sammich"});
```

h: Tamam, hadi role geri dönelim.

```
Game.clearText();
```

n4: (BIRAK _SENİN_ KAYGIN BIK BIK BIK _SENİN_ KORKUNA EN YAKIN OLANI BIK BIK OLAYI BİLİYORSUN ARTIK)

```
sfx("squeak");
hong({body:"0_squeeze"});
bb({body:"squeeze"});
```

(#act1_normal_choice)



# act1_normal

`hong({mouth:"0_neutral", eyes:"0_annoyed"})`

h: Harika, kurdum geri dönmüş. Müüüüthiş.

`hong({eyes:"0_neutral"})`

n: GÖREVİN İNSANINI *TEHLİKEDEN* KORUMAK

`bb({eyes:"look", mouth:"small_lock"})`

n: ASLINDA ŞU SANDVİÇ ONU ŞU AN *TEHLİKEYE* ATIYOR

n: ÇABUK, ONU UYAR!

```
sfx("squeak");
bb({body:"squeeze_talk"});
hong({body:"0_squeeze"});
```

b: İnsan! Dinle, tehlikedeyiz! Tehlike şu ki...

`bb({body:"squeeze"})`

n4: (BIRAK _SENİN_ KAYGIN ORTAYA ÇIKSIN! _SENİN_ KORKUNUN SÖYLEDİĞİNE EN YAKIN OLANI SEÇ)

(#act1_normal_choice)

# act1_normal_choice

[Öğle yemeğini tek başımıza yiyoruz! Yine!](#act1a_alone) `bb({body:"squeeze_talk"})`

[Yemek yerken hiç üretken değiliz!](#act1a_productive) `bb({body:"squeeze_talk"})`

[O beyaz ekmek bize zararlı!](#act1a_bread) `bb({body:"squeeze_talk"})`

# act1a_alone

```
bb({body:"normal", mouth:"small", eyes:"narrow"});
hong({body:"0_sammich"});
```

b: Yalnızlığın günde 15 sigara içmek kadar erken ölüme yol açtığını bilmiyor musun?-

`Game.OVERRIDE_TEXT_SPEED = 2;`

`bb({mouth:"normal", eyes:"normal_right"})`

b: (Holt-Lunstad 2010, PLoS Medicine)

`hong({eyes:"0_annoyed"})`

h: Şey, kaynak gösterdiğin için sağ ol ama--

`Game.OVERRIDE_TEXT_SPEED = 2;`

`bb({body:"fear", mouth:"normal", eyes:"fear"})`

b: Yani *hemen şimdi* biriyle takılmazsak kesin-

`bb({body:"panic"})`

b: ÖLECEĞİİİİİİİİİİİİİİİİİZ

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
hong({mouth:"0_shock", eyes:"0_shock"});
attack("18p", "alone");
publish("hp_show");
```

(...2500)

`_.fifteencigs = true`

n: *SEVİLMEMEK* KORKUSUNU KULLANDIN

(#act1b)

# act1a_productive

```
bb({body:"normal", mouth:"small", eyes:"normal"});
hong({body:"0_sammich"});
```

b: Hemen dizüstü bilgisayarını çıkarıp biraz çalış!

`hong({eyes:"0_annoyed"})`

h: Şey, klavyeme kırıntı dökülmesini isteme--

```
bb({mouth:"normal", eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Toplumun bedenine katkı sunmuyorsak bir toplum parazitiyiz demektir!

b: Toplum bedeni, toplum parazitlerini öldürecek ilaç için toplum doktoruna gider ve sonra--

```
bb({body:"panic", mouth:"normal", eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: ÖLECEĞİİİİİİİİİİİİİİİİİZ

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
hong({mouth:"0_shock", eyes:"0_shock"});
attack("18p", "bad");
publish("hp_show");
```

(...2500)

`_.parasite = true`

n: *KÖTÜ BİRİ OLMAK* KORKUSUNU KULLANDIN

(#act1b)

# act1a_bread

```
bb({body:"normal", mouth:"normal", eyes:"fear"});
hong({body:"0_sammich", eyes:"0_annoyed"});
```

h: O çalışmaların tekrarı yapılabilmiş--

```
bb({body:"fear", mouth:"normal", eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: İşlenmiş buğday kan şekerimizi fırlatacak, bütün uzuvlarımızı kesmek zorunda kalacaklar ve sonra-

`bb({body:"panic"})`

b: ÖLECEĞİİİİİİİİİİİİİİİİİZ

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
hong({mouth:"0_shock", eyes:"0_shock"});
attack("18p", "harm");
publish("hp_show");
```

(...2500)

`_.whitebread = true`

n: *ZARAR GÖRMEK* KORKUSUNU KULLANDIN

(#act1b)

# act1b

n: SÜPER ETKİLİ OLDU

`bb({mouth:"smile", eyes:"smile"});`

b: Gördün mü insan? Ben senin sadık bekçi kurdunum!

`bb({body:"pride_talk"});`

b: İçgüdülerine güven! Hislerin her zaman geçerlidir!

`bb({body:"pride"});`

n: İNSANININ ENERJİ ÇUBUĞUNU SIFIRLA

n: FİZİKSEL + SOSYAL + AHLAKİ İHTİYAÇLARINI KORUMAK İÇİN ŞUNLARI KULLANABİLİRSİN:

n: *ZARAR GÖRMEK* KORKUSU #harm#

n: *SEVİLMEMEK* KORKUSU #alone#

n: VE *KÖTÜ BİRİ OLMAK* KORKUSU #bad#

`Game.OVERRIDE_TEXT_SPEED = 1.25;`

n4: (İPUCU: SENİN EN DERİN, EN KARANLIK KORKULARINA DOKUNAN SEÇENEKLERİ OYNA!~)

h: ...

```
hong({body:"putaway"});
sfx("rustle");
bb({body:"normal", mouth:"normal", eyes:"normal"});
```

(...1000)

`Game.OVERRIDE_TEXT_SPEED = 1.5;`

h: biliyor musun, belki de telefona bakma vaktidir.

```
sfx("rustle2");
hong({body:"phone1", mouth:"neutral", eyes:"neutral"})
```

n: İNSANINI KORU

n: DÜNYADAN. BAŞKALARINDAN. KENDİSİNDEN.

n: İYİ ŞANSLAR

(...500)

`Game.clearText()`

(...500)

(#act1c)

# act1c

`music('battle', {volume:0.5})`

n: BİRİNCİ RAUNT: *SAVAŞ!*

`bb({body:"normal", mouth:"normal", eyes:"normal"});`

h: Hım. Facebook akışında bu hafta sonu bir parti olduğu yazıyor.

`bb({eyes:"uncertain"});`

b: O garip tip *her* hafta sonu parti vermiyor mu zaten?

`bb({eyes:"uncertain_right"});`

b: İçindeki hangi boşluğu doldurmaya çalışıyor? İçi fena hâlde sorunlu olmalı!

`hong({eyes:"surprise"});`

h: Ayrıca bana da davet gelmiş?

`bb({eyes:"fear", mouth:"normal"});`

b: O hâlde!

[Evet de, yoksa yalnızlıktan ölürüz!](#act1c_loner)

[Hayır de, orası zehirli maddelerle doludur!](#act1c_drugs)

[Görmezden gel, partilerin tadını kaçırıyoruz.](#act1c_sad)

# act1c_loner

{{if _.fifteencigs}}
b: Günde on beş sigara, insan! On beş!
{{/if}}

{{if !_.fifteencigs}}
`Game.OVERRIDE_TEXT_SPEED = 1.5;`
{{/if}}

{{if !_.fifteencigs}}
b: Sonra cenazemize kimse gelmeyecek, küllerimizi okyanusa dökecekler, bizi bir balina yutacak,
{{/if}}

{{if !_.fifteencigs}}
b: ve BALİNA KAKASI olacağız!
{{/if}}

{{if !_.fifteencigs}} `_.whalepoop = true` {{/if}}

(...500)

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "alone");
```

(...2500)

`bb({eyes:"normal"});`

{{if !_.fifteencigs}}
b: Yani evet, o partiye gitmeliyiz!
{{/if}}

{{if _.parasite}}
b: Yeter ki dizüstü bilgisayarı da götür; çalışalım da toplum paraziti olmayalım.
{{/if}}

{{if _.whitebread}}
b: Yeter ki BEYAZ EKMEK ikram etmesinler
{{/if}}

`hong({mouth:"anger", eyes:"anger"});`

h: ALLAH'IM. Yeter ki sus, tamam.

h: Evet diyeceğim.

{{if _.whalepoop}}
b: Balina kakası, insan! Balina kakası!
{{/if}}

`_.partyinvite="yes"`

(#act1d)

# act1c_drugs

`bb({mouth:"small", eyes:"fear"});`

{{if _.whitebread}}
b: ya da daha kötüsü... BEYAZ EKMEK
{{/if}}

{{if _.whitebread}}
`Game.OVERRIDE_TEXT_SPEED = 1.5;`
{{/if}}

{{if _.whitebread}}
b: O kadar çok uyuşturucu ve beyaz ekmekten aşırı doz alacağız ki şişman cesedimizi krematoryum fırınına sığdıramayacaklar!
{{/if}}

{{if !_.whitebread}}
b: O kadar çok maddeden aşırı doz alacağız ki cenaze levazımatçısı bedenimizin *zaten* nasıl mumyalandığına şaşıracak!
{{/if}}

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "harm");
```

(...2500)

{{if _.parasite}}
b: Hem parti yapamayız, çalışmamız gerek yoksa korkunç bir toplum paraziti oluruz!
{{/if}}

`hong({mouth:"anger", eyes:"anger"});`

h: ALLAH'IM. Yeter ki sus, tamam.

h: Hayır diyeceğim.

`_.partyinvite="no"`

(#act1d)

# act1c_sad

`bb({eyes:"uncertain_right", mouth:"normal"});`

`Game.OVERRIDE_TEXT_SPEED = 1.5;`

{{if _.fifteencigs}}
b: Tek yaptığımız bir köşede yalnızlığın günde 15 sigara kadar ölümcül olduğuna ağlamak.
{{/if}}

{{if _.parasite}}
b: Partilerde tek yaptığımız aslında üretken olmamız gerektiğini düşünüp kaygılanmak.
{{/if}}

{{if _.whitebread}}
b: Tek yaptığımız sağlıksız yiyeceklerin bizi nasıl öldüreceğinden endişelenmek.
{{/if}}

```
bb({mouth:"normal", eyes:"normal"});
hong({mouth:"neutral", eyes:"lookaway"});
```

h: acaba neden.

`hong({eyes:"neutral"});`

`Game.OVERRIDE_TEXT_SPEED = 1.5;`

b: Yani gidersek onları üzeceğiz, ama daveti reddedersek de onları üzeceğiz!

`bb({body:"fear", eyes:"fear"});`

`Game.OVERRIDE_TEXT_SPEED = 1.5;`

b: TEK YAPTIĞIMIZ İNSANLARI ÜZMEK, O YÜZDEN BİZ DE ÜZÜLMELİYİZ

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "bad");
```

(...2500)

`hong({mouth:"anger", eyes:"anger"});`

h: Of. Yeter ki sus, tamam.

h: Daveti görmezden geleceğim.

`_.partyinvite="ignore"`

(#act1d)

# act1d

```
bb({body:"normal", mouth:"normal", eyes:"normal"});
hong({mouth:"neutral", eyes:"annoyed"});
```

h: Neyse. Facebook çok yorucu. Daha sakin, daha az kaygı veren bir şeye ihtiyacım var.

`hong({eyes:"neutral"});`

h: Twitter'da neler yeni?

`bb({eyes:"look"});`

[Eyvah, şu korkunç habere bak!](#act1d_news)

[Eyvah, o tweet gizlice *bizi* mi kastediyor?](#act1d_subtweet)

[Hey, süt içen kedi GIF'i](#act1d_milk)


# act1d_news

```
bb({eyes:"pained1"});
music(null, {fade:2});
```

b: Tanrım, sanki dünya yanıyor, değil mi?

```
bb({eyes:"pained2"});
hong({mouth:"sad", eyes:"sad"});
```

b: Sanki her şey bitiyor, her şey ölüyor, mahvolmuşuz ve elimizden hiçbir şey gelmiyor gibi.

```
Game.OVERRIDE_TEXT_SPEED = 0.5;
bb({mouth:"shut"});
```

b: ...

`bb({mouth:"smile", eyes:"smile"});`

b: Hadi bu haberi retweet edelim!

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "harm");
```

(...2500)

`_.badnews=true`

```
music('battle', {volume:0.5});
hong({mouth:"anger", eyes:"anger"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Tamam retweet edeceğim yeter ki sus!

`hong({mouth:"neutral", eyes:"annoyed"});`

h: Boş ver, Snapchat'e bakalım.

(#act1e)


# act1d_subtweet

`bb({eyes:"fear"});`

b: Bu bir laf sokma tweet'i! Sinsi mi sinsi bir laf sokma!

`hong({eyes:"annoyed"});`

h: Muhtemelen değildir?

`bb({eyes:"narrow", mouth:"small"});`

b: ama ya herkes arkamızdan konuşuyorsa

h: Konuşm--

`bb({body:"fear", eyes:"fear", mouth:"normal"});`

b: YÜZÜMÜZE KARŞI ARKAMIZDAN

`hong({eyes:"sad", mouth:"sad"});`

h: Ben--

`bb({eyes:"narrow", mouth:"small"});`

b: ama *ya öyleyse*

h: S--

`bb({eyes:"narrow_eyebrow"});`

b: *ya öyleyse*

```
Game.OVERRIDE_TEXT_SPEED = 0.5;
hong({mouth:"shut"});
```

h: ...

(...1000)

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "alone");
```

(...2500)

`_.subtweet=true`

```
hong({mouth:"anger", eyes:"annoyed"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
```

h: pe-Kİ, Snapchat'i deneyeceğim.

(#act1e)

# act1d_milk

`hong({mouth:"smile", eyes:"neutral"});`

h: Heh evet çok tatlı, hemen retweet ettim, bence--

```
hong({mouth:"shock", eyes:"shock"});
bb({body:"scream"});
Game.OVERRIDE_TEXT_SPEED = 1.8;
```

b: KEDİLER SÜTÜ SİNDİREMEZ VE HAYVAN İSTİSMARINDAN KEYİF ALDIĞIMIZ İÇİN KORKUNÇ İNSANLARIZ

```
bb({body:"normal", mouth:"normal", eyes:"fear"});
attack("18p", "bad");
```

(...2500)


`_.catmilk=true`

```
hong({mouth:"anger", eyes:"annoyed"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
```

h: pe-Kİ, Snapchat'i deneyeceğim.

(#act1e)

# act1e

`hong({mouth:"neutral", eyes:"neutral"});`

h: Hım, dün geceden fotoğraflar. Demek o haftalık partiler *böyle* oluyormuş.

{{if _.partyinvite=="yes"}} (#act1e_said_yes) {{/if}}

{{if _.partyinvite=="no"}} (#act1e_said_no) {{/if}}

{{if _.partyinvite=="ignore"}} (#act1e_said_ignore) {{/if}}

# act1e_said_yes

`hong({mouth:"sad", eyes:"annoyed"});`

h: Of, benim kaygım için fazla kalabalık görünüyor.

h: Belki de davete evet dememeliydim?

```
hong({mouth:"neutral", eyes:"neutral"});
bb({mouth:"normal", eyes:"normal"});
```

[Cevabımızı değiştirmek mi? Gıcık gibi?!](#act1e_yes_dontchange)

[Cevabımızı değiştir! Çok kalabalık!](#act1e_yes_changetono)

{{if _.subtweet}}
[Evet, kesinlikle bize laf sokuyorlardı.](#act1e_ignore_subtweet)
{{/if}}

{{if _.badnews}}
[Dur, doğrulamadan retweet ettik.](#act1e_ignore_factcheck)
{{/if}}

{{if (!_.subtweet && !_.badnews)}}
[Biliyor musun, duruşun çok bozuk?](#act1e_ignore_posture)
{{/if}}

# act1e_yes_dontchange

```
bb({eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Geleceğimize güveniyorlardı ve şimdi güvenlerine ihanet mi ediyoruz? Yalnız ölmek mi istiyorsun?!

{{if _.fifteencigs}}
b: ON BEŞ. SİGARA.
{{/if}}

{{if _.whalepoop}}
b: BALİNA. KAKASI.
{{/if}}

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "alone");
```

(...2500)

```
hong({mouth:"anger", eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Sus sus, evet olarak bırakacağım!

(#act1f)

# act1e_yes_changetono

```
bb({eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: İnsan izdihamlarından haberin yok mu?

```
bb({body:"fear", mouth:"small", eyes:"narrow"});
hong({eyes:"sad", mouth:"sad"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: 2003'te Rhode Island'da bir gece kulübünde yangın çıkınca panikle çıkışlar tıkandı ve 100 kişi yanarak öldü-

```
bb({body:"normal", mouth:"normal", eyes:"fear"});
hong({mouth:"shock"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: BAŞIMIZA BUNUN GELMESİNİ Mİ İSTİYORSUN-

```
bb({body:"scream"});
Game.OVERRIDE_TEXT_SPEED = 2.5;
```

b: HAYIR DE HAYIR DE HAYIR DE HAYIR DE HAYIR DE HAYIR DE HAYIR DE HAYIR DE HAYIR D-


```
bb({body:"normal", eyes:"fear", mouth:"normal"});
hong({mouth:"shock", eyes:"shock"});
attack("18p", "harm");
```

(...2500)

```
hong({eyes:"anger", mouth:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Sus sus, cevabımı hayır yapacağım! Allah'ım!

(#act1f)

# act1e_said_no

`hong({mouth:"sad", eyes:"sad"});`

h: Hım... çok eğlenceli görünüyor.

h: Belki de davete hayır dememeliydim?

`bb({mouth:"normal", eyes:"normal"});`

[Cevabımızı değiştirmek mi? Gıcık gibi?!](#act1e_no_dontchange)

[Cevabımızı değiştir! Yalnız ölme!](#act1e_no_changetoyes)

{{if _.subtweet}}
[Evet, kesinlikle bize laf sokuyorlardı.](#act1e_ignore_subtweet)
{{/if}}

{{if _.badnews}}
[Dur, doğrulamadan retweet ettik.](#act1e_ignore_factcheck)
{{/if}}

{{if (!_.subtweet && !_.badnews)}}
[Biliyor musun, duruşun çok bozuk?](#act1e_ignore_posture)
{{/if}}

# act1e_no_dontchange

`bb({eyes:"anger"})`

b: Herkes bize güveniyordu!

b: ...onları rahat bırakıp, senin gibi iğrenç, tiksindirici {{if _.whitebread}}beyaz ekmek kemiren{{/if}} bir tipsiz olmadan güzelce eğlenmeleri içi--


```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "bad");
```

(...2500)

```
bb({body:"normal", eyes:"uncertain", mouth:"normal"});
hong({mouth:"anger", eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Sus sus, hayır olarak bırakacağım!

(#act1f)

# act1e_no_changetoyes

```
bb({body:"fear", eyes:"fear", mouth:"normal"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Kronik yalnızlık kortizol düzeyimizi artırır, kalp-damar hastalığı ve inme riskini yükseltir!

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "harm");
```

(...2500)

{{if _.fifteencigs}}
b: ON BEŞ. SİGARA.
{{/if}}

```
bb({body:"normal", eyes:"normal", mouth:"normal"});
hong({mouth:"anger", eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Sus sus, cevabımı evet yapacağım! Allah'ım!

(#act1f)

# act1e_ignore_subtweet

```
bb({eyes:"fear", mouth:"small"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Bütün sorunlu tweet'lerimiz başımıza patladı!

```
bb({body:"fear", eyes:"fear", mouth:"normal"});
Game.OVERRIDE_TEXT_SPEED = 1.7;
```

b: İfşa edilip linçleneceğiz, bilgi otoyolunda at sırtında iple sürükleneceğiz!

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "alone");
```

(...2500)

```
bb({body:"normal", eyes:"normal", mouth:"normal"});
hong({mouth:"anger", eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Sen niye böylesin ya?!

(#act1f)

# act1e_ignore_factcheck

```
bb({eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Dezenformasyon yayıyoruz! Özgür basına olan güveni yıkıyoruz!

```
bb({body:"scream"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Demokrasinin enkazından faşizmin doğmasının sebebi biz olacağız!

```
bb({body:"normal", eyes:"anger"});
hong({mouth:"shock", eyes:"shock"});
attack("18p", "bad");
```

(...2500)

```
hong({mouth:"anger", eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
_.factcheck = true;
```

h: Sen niye böylesin ya?!

(#act1f)

# act1e_ignore_posture

```
bb({eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Omurgan simide dönsün mü istiyorsun?! Ekranın üstüne kamburunu çıkarmayı kes!

```
bb({body:"meta"});
```

b: Bu senin için de geçerli.

```
bb({body:"normal", mouth:"normal"});
hong({mouth:"shock", eyes:"shock"});
attack("18p", "harm");
```

(...2500)

```
bb({body:"normal", eyes:"normal", mouth:"normal"});
hong({mouth:"anger", eyes:"anger"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

h: Sen niye böylesin ya?!

(#act1f)

# act1e_said_ignore

`hong({mouth:"sad", eyes:"sad"});`

h: Hım... çok eğlenceli görünüyor.

h: Belki de daveti görmezden gelmemeliydim?

`bb({mouth:"normal", eyes:"normal"});`

[Görmezden gelmeye devam, zaten oyunbozanız.](#act1e_ignore_continue)

[Aslında, evet de.](#act1e_ignore_changetoyes)

[Aslında, hayır de.](#act1e_ignore_changetono)

# act1e_ignore_continue

`hong({eyes:"annoyed"});`

h: Yine de görmezden gelmeye devam etmek biraz kabalık değil mi?

`bb({eyes:"normal_right"});`

b: E başkaları da hep *bizi* görmezden geliyor, yani

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "alone");
```

(...2500)

`bb({eyes:"normal"});`

b: yani ödeşmiş sayalım.

(#act1f)

# act1e_ignore_changetoyes

`hong({eyes:"surprise", mouth:"smile"});`

h: Eğlenmeme... izin mi veriyorsun?

b: Şey, yani, yalnızlık bizi *gerçekten* öldürebilir.

`hong({eyes:"neutral", mouth:"neutral"});`

(#act1e_no_changetoyes)

# act1e_ignore_changetono

`bb({eyes:"narrow"});`

b: Çok kalabalık. Kalabalıklar tehlikelidir.

(#act1e_yes_changetono)


# act1f

```
hong({mouth:"neutral", eyes:"neutral"});
bb({body:"normal", mouth:"normal", eyes:"normal"});
```

h: Her neyse. Yeni Tinder bildirimi.

`bb({eyes:"uncertain"})`

b: Ne, şu takılma uygulaması mı?

`hong({eyes:"annoyed"})`

h: Takılma uygulaması değil, sadece yeni insanlarla tanışma yol--

`bb({eyes:"narrow"})`

b: Takılma uygulaması.

```
hong({eyes:"surprise", mouth:"smile"});
bb({eyes:"normal"});
```

h: Aa, eşleşmem var! Tatlı görünüyor!

```
bb({eyes:"narrow_eyebrow"});
hong({eyes:"sad", mouth:"anger"})
```

h: Lütfen bunu da berbat etm--

```
bb({body:"panic"});
Game.OVERRIDE_TEXT_SPEED = 2.0;
```

b: TEHLİKE TEHLİKE TEHLİKE TEHLİKE TEHLİKE TEHLİKE

`bb({body:"fear", eyes:"fear", mouth:"normal"})`

[Başkaları tarafından *kullanılıyoruz*.](#act1f_used_by_others)

[Biz de başkalarını *kullanıyoruz*.](#act1f_using_others)

[EŞLEŞTİĞİN KİŞİ BİR SERİ KATİL](#act1f_killer)

# act1f_used_by_others

`bb({body:"point_crotch", eyes:"normal", mouth:"normal"})`

b: Rastgele kaçamaklar aşağıdaki boşluğu doldurabilir belki,

b: ama asla şu boşluğu dolduramaz...

`bb({body:"point_heart", eyes:"pretty", mouth:"small"})`

b: *buradaki* boşluğu.

(...1000)

```
bb({body:"normal", mouth:"normal", eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Uzun lafın kısası YALNIZ ÖLECEĞİZ

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "alone");
```

(...2500)

`_.hookuphole=true`

(#act1g)

# act1f_using_others

`bb({eyes:"narrow", mouth:"small"})`

b: İnsanların mahrem yerlerini toplanacak Pokémon mu sanıyorsun?

```
bb({body:"sing", eyes:"pretty", mouth:"shut"});
music("pokemon");
Game.clearText();
Game.FORCE_CANT_SKIP = true;
```

```
Game.FORCE_TEXT_DURATION = 1000;
Game.FORCE_NO_VOICE = true;
```

b: ♫ (pokémon tema müziği)-

(...5600)

```
bb({mouth:"normal"});
Game.FORCE_TEXT_DURATION = 2400;
```

b: ♫ En ^fırlama^ ben olmalıyım-

(...500)

```
bb({eyes:"narrow", mouth:"small"});
Game.FORCE_TEXT_DURATION = 2100;
```

b: ♫ Kimsenin olmadığı kadar-

(...1500)

```
bb({eyes:"pretty"});
Game.FORCE_TEXT_DURATION = 2300;
```

b: ♫ Bacak, ^kalça^, göz alıcı hatlar-

(...500)

```
bb({eyes:"fear", mouth:"normal"});
Game.FORCE_TEXT_DURATION = 2000;
```

b: ♫ Terli ^kasık^ ve ^popo^lar!-

(...1000)

```
bb({eyes:"smile", mouth:"smile"});
Game.FORCE_TEXT_DURATION = 1000;
```

b: ♫ ÇAPKIN-MON! HEPSİNİ YA-

```
Game.FORCE_CANT_SKIP = false;
Game.clearText();
music(false);
bb({body:"normal", mouth:"normal", eyes:"normal"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Kısacası insanları kullanan çıkarcı biriyiz.

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "bad");
```

(...2500)

`_.pokemon=true`

(#act1g)

# act1f_killer

`Game.OVERRIDE_TEXT_SPEED = 1.5;`

{{if _.whitebread}}
b: Seni bir kuyuya kapatıp derini kıyafet gibi giymek için şişmanlatana kadar zorla beyaz ekmek yedirecekler!
{{/if}}

{{if _.parasite}}
b: Kafana pomodoro sayacıyla vurup "DAHA ÜRETKEN OLMALIYDIN SENİ PARAZİT" diyecekler
{{/if}}

{{if !_.whitebread && !_.parasite}}
b: Etini kanlı konfeti gibi parçalayıp iç organlarını süs şeridi yapacaklar, kanını da parti kâsesine karıştıracaklar!
{{/if}}

{{if !_.whitebread && !_.parasite}}
b: NASILMIŞ parti daveti?!
{{/if}}

```
hong({mouth:"shock", eyes:"shock"});
attack("18p", "harm");
```

(...2500)

`_.serialkiller=true`

(#act1g)

# act1g

```
bb({body:"normal", mouth:"normal", eyes:"look"});
hong({body:"2_tired"});
Game.OVERRIDE_TEXT_SPEED = 0.5;
music(false);
```

h: ...

(...500)

h: bu oyundan çok sıkıldım.

(...700)

`Game.OVERRIDE_TEXT_SPEED = 1.5;`

h:
{{if _.fifteencigs}}"yalnızlık bizi öldürecek"... {{/if}}
{{if _.parasite}}"toplum parazitiyiz"... {{/if}}
{{if _.whitebread}}"onu yeme, bizi öldürecek"... {{/if}}
{{if _.subtweet}}"arkamızdan konuşuyorlar"... {{/if}}
{{if _.badnews}}"dünya yanıyor"... {{/if}}
{{if _.hookuphole}}"yalnız öleceğiz"... {{/if}}
{{if _.serialkiller}}"o bir seri katil"... {{/if}}
{{if _.catmilk}}"kediler süt sindiremez"... {{/if}}
{{if _.pokemon}}^berbat^ bir parodi şarkı... {{/if}}

h: sadece hayatımı yaşamak istiyorum.

h: bütün bu... acıdan kurtulmak istiyorum.

`bb({eyes:"look_sad"});`

b: Hey... insan...

`Game.OVERRIDE_TEXT_SPEED = 0.5;`

b: Her şey yoluna girecek.

(...600)

`bb({body:"point_heart", eyes:"look_sad_smile", mouth:"smile"});`

b: Sadık bekçi kurdun olarak, gözümü hep tehlikelerin üzerinde tutacağım ve seni korumak için elimden geleni yapacağım.

`bb({body:"normal", eyes:"look_sad", mouth:"smile"});`

b: Söz veriyorum.

(...600)

```
bb({body:"normal", eyes:"normal", mouth:"normal"});
hong({body:"phone1", eyes:"neutral", mouth:"neutral"});
```

h: Son uygulama. Instagram. Neler varmış?

`hong({eyes:"sad"});`

h: Yine... parti fotoğrafları.

`hong({mouth:"sad"});`

h: Herkes çok mutlu görünüyor. Endişesiz. Kaygısız.

`hong({mouth:"anger"});`

h: Tanrım, ben niye onlar gibi olamıyorum? Niye sadece *normal* olamıyorum?

`bb({eyes:"normal_right"});`

b: Partilerden söz açılmışken, bu hafta sonunun daveti hakkında. İşte SON kararım:

`bb({eyes:"normal"});`

[Gitmeliyiz.](#act1g_go) `Game.OVERRIDE_CHOICE_LINE=true`

[Gitmemeliyiz.](#act1g_dont) `Game.OVERRIDE_CHOICE_LINE=true`

# act1g_go

`_.act1g = "go"`

(#act1h)

# act1g_dont

`_.act1g = "dont"`

(#act1h)

# act1h

b: Git--

```
bb({eyes:"wat", mouth:"small"});
hong({body:"2_fuck"});
```

h: *^DEFOL^.*

`hong({body:"2_you"});`

h: GİT.

(...500)

b: n

(...1500)

`bb({eyes:"wat_2"});`

b: ne?

`hong({body:"phone1", eyes:"anger", mouth:"anger"});`

h: O partiye EVET diyeceğim,

{{if _.act1g=="go"}}
h: Sen istedin diye DEĞİL, *BEN* istediğim için.
{{/if}}

{{if _.act1g=="dont"}}
h: Tam da sen istemediğin İÇİN.
{{/if}}

```
hong({body:"putaway"});
sfx("rustle");
```

h: Kontrolün bende DEĞİL.

```
sfx("rustle2");
hong({body:"0_sammich", eyes:"0_annoyed", mouth:"0_neutral"});
```

h: Şimdi izninle şu nefis sandviçi sonunda huzur içinde yiyeceğim.

`hong({body:"2_sammich_eat"});`

(...601)

```
sfx("sandwich");
hong({body:"2_sammich_eaten", eyes:"0_lookaway", mouth:"0_chew1"})
```

(...601)

```
bb({body:"normal", eyes:"uncertain", mouth:"shut"});
Game.OVERRIDE_TEXT_SPEED = 0.5;
```

b: ...

```
bb({eyes:"normal_right"});
Game.OVERRIDE_TEXT_SPEED = 1;
```

b: ...

```
bb({eyes:"fear"});
Game.OVERRIDE_TEXT_SPEED = 4;
```

b: ..................

(...500)

`bb({mouth:"normal"});`

[AAAHHH ÖLECEĞİZ](#act1h_death) `Game.OVERRIDE_CHOICE_LINE = true;`

[AAAHHH HERKES BİZDEN NEFRET EDİYOR](#act1h_loneliness) `Game.OVERRIDE_CHOICE_LINE = true;`

[AAAHHH KORKUNÇ İNSANLARIZ](#act1h_worthless) `Game.OVERRIDE_CHOICE_LINE = true;`

# act1h_death

```
bb({body:"fear"});
Game.OVERRIDE_TEXT_SPEED = 3;
```

b: AAAHHH ÖLECEĞİZ AAAAAAHHHHHHH

```
hong({body:"3_defeated1"});
attack("100p", "harm");
```

(...2500)

(#act1i)

# act1h_loneliness

```
bb({body:"fear"});
Game.OVERRIDE_TEXT_SPEED = 3;
```

b: AAAHHH HERKES BİZDEN NEFRET EDİYOR AAAAAAHHHHHHH

```
hong({body:"3_defeated1"});
attack("100p", "alone");
```

(...2500)

(#act1i)

# act1h_worthless

```
bb({body:"fear"});
Game.OVERRIDE_TEXT_SPEED = 3;
```

b: AAAHHH KORKUNÇ İNSANLARIZ AAAAAAHHHHHHH

```
hong({body:"3_defeated1"});
attack("100p", "bad");
```

(...2500)

(#act1i)

# act1i

```
bb({mouth:"smile_lock", eyes:"smile", body:"normal"});
music('battle', {volume:0.5});
```

n: TEBRİKLER

(...500)

n: İNSANININ FİZİKSEL + SOSYAL + AHLAKİ İHTİYAÇLARINI BAŞARIYLA KORUDUN

n: BAK, NE KADAR DA MİNNETTAR!

(...500)

n: ARTIK ENERJİSİ SIFIR OLDUĞUNA GÖRE, EYLEMLERİNİ DOĞRUDAN KONTROL EDEBİLİRSİN

`bb({mouth:"smile", eyes:"normal"});`

n: BİTİRİCİ HAMLEYİ SEÇ

`bb({mouth:"small_lock", eyes:"fear"});`

n: *İŞİNİ BİTİR*

[{SAVAŞ: Stres veren telefonunu cezalandır!}](#act1i_phone) `Game.OVERRIDE_CHOICE_LINE=true`

[{KAÇ: Top gibi kıvrıl ve ağla!}](#act1i_cry) `Game.OVERRIDE_CHOICE_LINE=true`

# act1i_phone

`bb({mouth:"normal", eyes:"narrow"})`

b: Telefonun sana panik atak geçirtiyordu!

`bb({eyes:"anger"})`

b: Zuckerberg ve tayfası risk sermayesi uğruna ruh sağlığını rehin alıyor!

```
bb({body:"fear", eyes:"fear"});
hong({body:"3_defeated2"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Telefonunu cezalandır! Parçala! Yok et!

```
Game.OVERRIDE_TEXT_SPEED = 2.5;
bb({body:"flail"});
hong({body:"3_defeated3"});
_.act1_ending = "fight";
```

b: YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK ET YOK E--

(#act1j)

# act1i_cry

`bb({eyes:"fear", mouth:"normal"})`

b: Bütün dünya tehlikelerle dolu!

```
bb({body:"fear"});
hong({body:"3_defeated2"});
Game.OVERRIDE_TEXT_SPEED = 1.5;
```

b: Armadillo gibi yap! Öz savunma için top gibi kıvrıl!

```
Game.OVERRIDE_TEXT_SPEED = 2.5;
bb({body:"flail"});
hong({body:"3_defeated3"});
_.act1_ending = "flight";
```

b: KIVRIL VE AĞLA KIVRIL VE AĞLA KIVRIL VE AĞLA KIVRIL VE AĞLA KIVRIL VE AĞLA KIVRIL VE AĞ--

(#act1j)

# act1j

`SceneSetup.act1_outro()`
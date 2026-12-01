# act4

```
SceneSetup.act4();
publish("SAVE_GAME", ["act4"]);
Game.FORCE_CANT_SKIP = true;
```

(...5001)

```
publish("set_how_many_prompts", [1]);
Game.FORCE_CANT_SKIP = false;
Game.CLICK_TO_ADVANCE = true;
```

n3: (oyun otomatik kaydedildi)

```
Game.clearText();
Game.FORCE_CANT_SKIP = true;
```

(...1001)

```
var hong_frame = _.INJURED ? 9 : 0;
publish("act4", ["hong_walks_in",hong_frame]);
sfx("grass_step1", {volume:0.1});
```

(...666)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step2", {volume:0.2});
```

(...666)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step1", {volume:0.25});
```

(...666)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step2", {volume:0.3});
```

(...666)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step1", {volume:0.35});
```

(...1667)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step2", {volume:0.35});
```

(...666)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step1", {volume:0.35});
```

(...666)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step2", {volume:0.35});
```

(...1333)

```
publish("act4", ["hong_walks_in", "next"]);
sfx("grass_step1", {volume:0.20});
```

(...167)

```
publish("act4_hong_sits");
```

(...66)

```
publish("act4", ["hong_transition", "next"]);
sfx("squeak");
```

(...133)

`publish("act4", ["hong_transition", "next"]);`

(...1333)

```
publish("act4", ["hong_transition", "next"]);
sfx("rustle");
```

(...333)

`publish("act4", ["hong_transition", "next"]);`

(...1001)

```
publish("act4", ["hong_transition", "next"]);
```

(...333)

```
publish("act4", ["hong_transition", 9]);
sfx("sandwich");
```

(...333)

`publish("act4", ["hong_transition", 10]);`

(...333)

`publish("act4", ["hong_transition", 9]);`

(...333)

`publish("act4", ["hong_transition", 10]);`

(...333)

`publish("act4", ["hong_transition", 9]);`

(...333)

`publish("act4", ["hong_transition", 10]);`

(...333)

`publish("act4", ["hong_transition", "next"]);`

(...1466)

`publish("act4-out-1");`

(...201)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

`publish("act4", ["hong_transition", "next"]);`

(...99)

```
publish("act4-show-chars");
Game.FORCE_CANT_SKIP = false;
```

(...901)

`hong({body:"sigh_1"})`

(...601)

```
hong({body:"sigh_2"});
bb({eyes:"look_down"});
```

h: *of*

```
hong({body:"hold", eyes:"normal", mouth:"normal"});
bb({eyes:"normal"});
```

h: Peki bu hikâyeden çıkaracağımız ^lanet^ ders neydi?

`hong({body:"one_up", eyes:"annoyed"})`

h: Ne *öğrendik* ki sanki? Aptallık *ettim*, "arkadaşlarım" beni *kullandı* ve neredeyse *ölüyorduk* be.

`hong({body:"normal", eyes:"normal"})`

{{if _.INJURED}}
[Evet, hastane faturası da cabası.](#act4a_bill)
{{/if}}

{{if !_.INJURED}}
[Evet, karaciğer hasarı da cabası.](#act4a_liver)
{{/if}}

[Evet, en kötü senaryo *buydu* zaten.](#act4a_worst)

[Evet, ben haklıydım.](#act4a_right)

# act4a_bill

`hong({eyes:"annoyed_l", mouth:"narrow"});`

h: Doğru. Sigortam "^aptallık^ yapma"yı kapsamıyordur herhâlde.

`hong({eyes:"annoyed", mouth:"normal"});`

b: Yine de... hayatta kaldık!

`hong({eyes:"normal"});`

h: ?

(#act4b)

# act4a_liver

`bb({eyes:"normal_d"});`

b: Ömrümüzden birkaç yıl yediğimiz kesin...

`bb({eyes:"surprise"});`

b: Ama en azından hâlâ bir ömrümüz *var*! Hayatta kaldık!

```
hong({eyes:"surprise"});
bb({eyes:"normal"});
```

h: ?

(#act4b)

# act4a_worst

`bb({eyes:"normal_d"});`

b: Yine de...

h: Hı?

`bb({eyes:"surprise"});`

b: Hayatta kaldık!

(#act4b)

# act4a_right

`bb({eyes:"normal_d"});`

b: Ama... sen de haklıydın.

`hong({eyes:"surprise"});`

h: Hı?

`bb({eyes:"normal"});`

b: Yalancı çoban gibi hep "kurt var" diye bağıran bendim. *Gerçek* tehlike gelince bana haklı olarak inanmadın.

`bb({eyes:"surprise_r"});`

b: Yine de hayatta kaldık!

(#act4b)

# act4b

```
bb({eyes:"normal", mouth:"normal"});
hong({eyes:"normal", mouth:"normal"});
```

b: Her şeye rağmen hâlâ buradayız.

`hong({eyes:"suspect"});`

{{if _.INJURED}}
h: Az kalsın ölümden döndüğümüzü düşünürsek bayağı sakin görünüyorsun.
{{/if}}

{{if !_.INJURED}}
h: Az kalsın ölümden dönmenin *kıyısından* döndüğümüzü düşünürsek bayağı sakinsin.
{{/if}}

```
hong({eyes:"normal"});
bb({eyes:"annoyed_d", mouth:"narrow"});
```

b: Eh, bunun yanında diğer her şey daha az korkutucu geliyor. Bir de beni düşündürdü.

`bb({eyes:"normal", mouth:"normal"});`

b: Benim seninle savaşmam işe yaramıyorsa, çünkü seni korumuyorsa...

h: Ama benim seninle savaşmam *da* işe yaramıyorsa, çünkü sadece daha çok bağırmana yol açıyorsa...

`bb({eyes:"normal_r"})`

b: O zaman belki...

`bb({eyes:"normal"})`

h: Belki de savaşmamız gerekmiyordur.

```
Game.FORCE_CANT_SKIP = true;
Game.clearText();
```

(...301)

`publish("smash",[0]);`

(...2001)

```
publish("smash",[1]);
sfx("smash_glass");
```

(...2601)

```
publish("smash",[2]);
bb({eyes:"normal", mouth:"normal"});
hong({eyes:"normal", mouth:"normal"});
```

(...2001)

`Game.FORCE_CANT_SKIP = false;`

(#act4b_2)

# act4b_2

```
music('dontfight',{fade:5, volume:0.6});
bb({eyes:"annoyed_d"});
```

b: Ben Koca Kötü Kurt değilim. Ama bekçi kurdu da değilim.

`bb({eyes:"sad_d"})`

b: Barınaktan çıkmış, hırpalanmış bir köpeğim.

`bb({eyes:"sad"})`

b: Zor şeyler yaşadık. Belki travma, belki ihmal. Bu yüzden bazen aşırı tepki verip şöyle yapıyorum:

```
sfx("yaps", {volume:0.6});
bb({body:"yap_1"});
Game.FORCE_CANT_SKIP = true;
Game.WORDS_HEIGHT_BOTTOM = 215;
Game.FORCE_TEXT_DURATION = 90;
Game.FORCE_NO_VOICE = true;
```

b: HAV HAV HAV HAV HAV

(...1884)

```
Game.WORDS_HEIGHT_BOTTOM = -1;
Game.FORCE_CANT_SKIP = false;
bb({body:"normal", mouth:"scream", eyes:"scream_sad"});
```

b: Ama korkak bir köpek olmak *istemiyorum*! Seni korumak istiyorum! İyi bir köpek olmak istiyorum!

`bb({eyes:"sad", mouth:"normal"});`

b: İnsan... bu kurdu evcilleştirmeme yardım eder misin?

`hong({eyes:"sad"})`

h: Ben... denerim.

`hong({eyes:"normal_l", body:"chin", mouth:"narrow"})`

h: Tamam. Duygularla sağlıklı ilişki. İlişkiler iletişim ister. O zaman iletişim kuralım.

`hong({eyes:"normal", body:"hands_1", mouth:"normal"})`

h: Önümüzdeki beş dakika aşırı yapay gelebilir ama alışana kadar rol yapalım.

```
hong({body:"hands_2", mouth:"normal"});
```

h: Sevgili içimdeki kurt... *sen* nasıl hissediyorsun?

n2: KULLANILAN TOPLAM KORKU:

n2: *ZARAR GÖRMEK* {{_.attack_harm_total}}, *SEVİLMEMEK* {{_.attack_alone_total}}, *KÖTÜ BİRİ OLMAK* {{_.attack_bad_total}}

n2: ÖNCE HANGİ KORKUDAN KONUŞALIM? (DİĞERLERİNİ SONRA KONUŞABİLİRSİN)

```
_.a4_fears_discussed = 0;
_.num_thanks = 0;
hong({body:"normal"});
bb({eyes:"normal"});
```

[Zarar göreceğiz diye korkuyorum.](#act4_harm)

[Yalnız kalacağız diye korkuyorum.](#act4_alone)

[Kötü biriyiz diye korkuyorum.](#act4_bad)

# act4_harm

```
_.a4_talked_about_harm = true;
_.a4_fears_discussed += 1;
```

`bb({eyes:"normal_d"})`

b: Fiziksel güvenlik ihtiyacını korumak istiyorum,

`bb({eyes:"sad_d"})`

b: Ama *tüm dünya* çok tehlikeli görünüyor. Trajedi ve kötülükle dolu.

`bb({eyes:"sad"})`

{{if _.a4_fears_discussed==1}}
b: Bilmem, hep *benim* ne diyeceğimi seçtiğim yeter. *Sen* ne diyorsun, insan?
{{/if}}

{{if _.a4_fears_discussed==2}}
b: Söz yine sende, insan. Sen ne düşünüyorsun?
{{/if}}

{{if _.a4_fears_discussed==3}}
b: Başka bir fikrin var mı, insan?
{{/if}}

`Game.OVERRIDE_CHOICE_SPEAKER = "h"`

[Haklısın. O zaman kendimizi koruyalım.](#act4_harm_skills)

[Kendimizi *daha fazla* tehlikeye maruz bırakalım.](#act4_harm_exposure)

[Teşekkür ederim.](#act4_thanks) `_.thanks_for = "fiziksel güvenliğimi";`

# act4_harm_skills

`bb({eyes:"look_down", body:"paw"})`

b: Ama... nasıl? Dişlerim ve pençelerim var ama ben sadece bir metaforum.

```
bb({ body:"normal", eyes:"normal" });
hong({ body:"one_up", eyes:"surprise" });
```

h: Öz savunma öğrenebiliriz? Birbirini kollayan bir topluluğa katılabiliriz? Genel sağlığımızı ve kişisel sınırlarımızı güçlendirebiliriz?

```
bb({ eyes:"annoyed_r" });
hong({ body:"normal", eyes:"normal" });
```

b: Olabilir ama...

[Nereden başlayacağız ki?](#act4_harm_skills_start)

[Ya yine de işe yaramazlarsa?](#act4_harm_skills_work)

[Ya "güvenlik" işini abartırsak?](#act4_harm_skills_overboard)

# act4_harm_skills_start

`bb({ eyes:"sad_d" })`

b: Yapacak çok şey var, kendimizde düzeltecek çok şey var. Nereden *başlayacağız* ki?

`hong({ body:"shrug", eyes:"surprise" })`

h: Tam şu anda başlıyoruz.

`bb({ eyes:"normal", mouth:"narrow" })`

b: He?

```
bb({ body:"normal", mouth:"normal" });
hong({ body:"normal", mouth:"normal", eyes:"normal"});
```

h: Şu an sağlıklı iletişim pratiği yapıyoruz. Bu da tehlikeyi daha az yanlış alarmla, daha iyi fark etmemizi sağlayacak,

`hong({ eyes:"surprise" });`

h: *Bu* da bizi zarardan korumaya yardım edecek!

`hong({ eyes:"normal", mouth:"normal" });`

h: Dolayısıyla: işte *bu*, öz savunma eğitimidir.

`bb({ eyes:"normal_r" })`

b: Hı. Ben daha çok şunu bekliyordum:

```
Game.FORCE_CANT_SKIP = true;
Game.clearText();
hong({ eyes:"sad", mouth:"smile" });
bb({ body:"karate_1" });
sfx("hiya");
```

(...1001)

`Game.FORCE_CANT_SKIP = false;`

(#act4_something_else)

# act4_harm_skills_work

`bb({ eyes:"normal" });`

h: Doğru, kendimizi %100 korumanın yolu yok...

`hong({ body:"one_up" });`

h: Ama %1'lik bir iyileşme bile hiç yoktan iyidir, değil mi?

```
bb({ eyes:"annoyed" });
hong({ normal:"one_up" });
```

b: Bardağın %99'unu boş değil, %1'ini dolu mu görüyorsun?

`bb({ eyes:"normal" });`

h: Çölde mahsur kaldıysan o %1 bile çok şey ifade eder.

`bb({ eyes:"closed" });`

b: Eh. Şerefe o zaman.

(#act4_something_else)

# act4_harm_skills_overboard

`bb({ body:"chest", eyes:"annoyed" })`

b: Yani uyarılarımı görmezden gelmenin tek sebebi, güvenlik işini *benim* abartmamdı!

`bb({ body:"normal", eyes:"normal" })`

h: Yok, haklısın. Güvenliği kararında tutmalıyız. Her şeyin fazlası zarar.

`bb({ eyes:"suspect" })`

b: Pardon, *HER ŞEYİN* mi kararı?

`hong({ eyes:"annoyed" })`

h: *Makul sayıda şeyin* kararında olması.

```
bb({ eyes:"closed" });
hong({ eyes:"normal" });
```

b: İfadelerini kendi içinde özyinelemeli olarak tutarlı kıldığın için teşekkürler.

(#act4_something_else)


# act4_harm_exposure

`bb({ mouth:"scream_talk", eyes:"scream", MOUTH_LOCK:true });`

b: *NE*

```
bb({ mouth:"narrow", eyes:"suspect" });
hong({ body:"one_up" });
```

h: Yani diyelim ki bir köpek gök gürültüsünden korkuyor.

`hong({ body:"hands_1" });`

h: Eğitmenlerin kullandığı bir yöntem, kısık seste gök gürültüsü kaydı çalıp sakin kaldığında köpeğe ödül vermektir.

`hong({ body:"hands_2" });`

h: Birkaç gün içinde eğitmen sesi azar azar açar, ta ki köpek gök gürültüsü korkusunu yenene kadar.

```
hong({ body:"normal", eyes:"surprise" });
bb({ mouth:"normal", eyes:"normal" });
```

h: Buna maruz bırakma terapisi deniyor!

`hong({ body:"point", eyes:"normal" });`

h: Sen de köpek olduğuna göre sende de işe yarar, değil mi? Tüm memelilerde aynı savaş-ya-da-kaç tepkisi var.

`hong({ body:"normal" });`

[Ya *fazla* duyarsızlaşırsak?](#act4_harm_exposure_overboard)

[Ya *gerçek* tehlikeye maruz kalırsak?](#act4_harm_exposure_hurt)

[Ben kurdum, köpek değilim.](#act4_harm_exposure_dog) `bb({ eyes:"suspect" })`

# act4_harm_exposure_dog

h: Ben de şefkat ve sabırla seni tatlı mı tatlı bir yavru köpeğe dönüştüreceğim.

`bb({ MOUTH_LOCK:true })`

b: ...

`bb({ eyes:"sad", mouth:"smile" })`

b: Ya ama.

(#act4_something_else)

# act4_harm_exposure_overboard

`bb({ eyes:"annoyed" })`

b: Korkunu kapatınca ne olduğunu *az önce* gördük; kendini *gerçekten* tehlikeli durumlara sokuyorsun.

`bb({ eyes:"angry_r", body:"one_up" })`

b: Hem *aşırı* duyarsızlaşma bizi psikopata çevirmez mi?

`bb({ mouth:"scream", eyes:"scream", body:"two_up" })`

b: Yakında korku filmlerindeki vahşet sahnelerini izlerken kendimize ödül veririz!

`hong({ eyes:"annoyed" })`

h: Şey... bununla gök gürültüsü arasında bir çizgi var bence.

`bb({ body:"normal", mouth:"normal", eyes:"suspect" })`

b: Ama tam olarak *nerede*, insan? *Nerede?!*

`hong({ eyes:"surprise", body:"one_up" })`

h: Bilmiyorum. Ama *sen* bana yardım edebilirsin!

`hong({ eyes:"normal", body:"normal" })`

h: Seninle konuşup uzlaşarak o çizgiyi birlikte çizeceğiz.

`bb({ body:"paw", mouth:"narrow", eyes:"closed" })`

b: Tamam. Ama başparmağım yok, yani çizimi senin yapman gerekecek.

(#act4_something_else)

# act4_harm_exposure_hurt

`bb({ body:"two_up", eyes:"angry_r" })`

{{if _.INJURED}}
b: Mesela: bildiğin *çatıdan* atladık!
{{/if}}

{{if !_.INJURED}}
b: Mesela: az kalsın bildiğin *çatıdan* atlıyorduk!
{{/if}}

```
hong({ eyes:"annoyed" });
bb({ body:"normal", eyes:"annoyed" });
```

h: Yok, haklısın. Fazla ileri *gidilebilir*.

`hong({ eyes:"normal" });`

h: İşte bu yüzden maruz bırakma yapacaksak küçükten başlayıp azar azar ilerleyeceğiz.

h: *Gerçek* tehlikenin hemen eşiğinde duracağız.

`bb({ eyes:"annoyed_r", mouth:"narrow" });`

b: Evet, yüksek sesli gök gürültüsü dinlemekle fırtınada sivri metal şapka takmak arasındaki sınırı ben de çizerim.

(#act4_something_else)

# act4_thanks

`_.num_thanks += 1`

{{if _.num_thanks==1}}
(#act4_thanks_1)
{{/if}}

{{if _.num_thanks==2}}
(#act4_thanks_2)
{{/if}}

{{if _.num_thanks==3}}
(#act4_thanks_3)
{{/if}}

# act4_thanks_1

`bb({ MOUTH_LOCK:true })`

b: ...

`bb({ eyes:"annoyed" })`

b: Dur, hissettiklerime karşı ya da destekleyen hiçbir argüman yok mu? Sadece... "teşekkür ederim" mi?

`hong({ eyes:"surprise", body:"shrug" })`

h: Evet! Benim {{_.thanks_for}} bu kadar önemsediğin için teşekkür ederim.

```
bb({ eyes:"closed_annoyed", MOUTH_LOCK:true });
hong({ eyes:"normal", body:"normal" });
```

b: ...

h: İyi misin?

`bb({ eyes:"super_sad", mouth:"narrow" });`

b: Bana daha önce hiç *teşekkür ederim* dememiştin.

`hong({ mouth:"smile" });`

h: Oy benim kocaman tüylü panik kurdum.

(#act4_something_else)

# act4_thanks_2

h: Aşırı tepki versen de {{_.thanks_for}} gözetmeye çalışmanı takdir ediyorum.

`bb({ eyes:"annoyed" })`

b: Bir dakika... bu korkular hakkında gerçekten konuşmaktan kaçmak için "teşekkür ederim" deyip geçiştirmiyorsun, değil mi?

```
bb({ eyes:"normal" });
hong({ eyes:"annoyed", body:"chin" });
```

h: Şey, işler karmaşık ve her zaman hazır cevaplarım olmuyor.

`hong({ eyes:"annoyed_l", body:"one_up" })`

h: Hayat da önüne 3 tane hazır diyalog seçeneği koymuyor ki.

`hong({ eyes:"normal", mouth:"smile", body:"normal" })`

h: Ama şimdilik en azından teşekkür edebilirim.

b: Eh, beni sabırla dinlediğin için ben de sana teşekkür ederim.

`bb({ eyes:"closed" });`

b: Seni küçük, tüysüz memeli canlı.

(#act4_something_else)

# act4_thanks_3

h: Havlaman beni korkutsa da sadece {{_.thanks_for}} korumaya çalışıyorsun.

`bb({ eyes:"smile_r" });`

b: Bak, bana böyle iltifat etmeye devam edersen internet hakkımızda garip şeyler düşünecek.

```
bb({ eyes:"smile" });
hong({ eyes:"annoyed" });
```

h: Amaan, ben sadece savunmasız bir üniversiteliyim, sen de kocaman korkunç bir kurtsun. En kötü ne olabili--

`hong({ eyes:"normal", body:"point" });`

h: Yok, bunu hiç cevaplama.

(#act4_something_else)




# act4_alone

```
_.a4_talked_about_alone = true;
_.a4_fears_discussed += 1;
```

`bb({ eyes:"sad_d" });`

b: O derin insani aidiyet ihtiyacını karşıladığından emin olmak istiyorum...

`bb({ eyes:"sad_u" });`

b: Ama biri bizi — *gerçek* bizi — tanırsa herkesi korkutup kaçırırız diye endişeleniyorum.

`bb({ eyes:"sad" });`

{{if _.a4_fears_discussed==1}}
b: Bilmem, hep *benim* ne diyeceğimi seçtiğim yeter. *Sen* ne diyorsun, insan?
{{/if}}

{{if _.a4_fears_discussed==2}}
b: Söz yine sende, insan. Sen ne düşünüyorsun?
{{/if}}

{{if _.a4_fears_discussed==3}}
b: Başka bir fikrin var mı, insan?
{{/if}}

`Game.OVERRIDE_CHOICE_SPEAKER = "h"`

[Katılıyorum: sosyal hayatımız üzerine çalışalım.](#act4_alone_skills)

[Bence insanlar bizi seviyor. Deneyip görelim mi?](#act4_alone_experiment)

[Teşekkür ederim.](#act4_thanks) `_.thanks_for = "sosyal aidiyetimi";`

# act4_alone_skills

```
bb({ eyes:"normal" });
hong({ body:"chin" });
```

h: Soru sorma, dinleme, empati kurma, açık ve kırılgan olabilme gibi beceriler çalışabiliriz?

`hong({ eyes:"normal_l" });`

h: Ya da arkadaşlarla buluşma ayarlamak, düzenli etkinliklere gitmek gibi daha iyi sosyal alışkanlıklar edinebiliriz?

`hong({ body:"one_up" });`

h: Reddedilmeyle başa çıkma konusunda da rahatlamayı öğrenebiliriz.

`hong({ eyes:"normal" });`

h: Ya da insanların bizi reddetmediğini, sadece yorgun ya da doğuştan "^uyuz^ bakışlı" olduğunu anlamayı.

```
hong({ body:"normal" });
bb({ eyes:"annoyed_r" });
```

b: Bayağı seçenek var. Ama şu "sosyal beceri öğrenme" konusunda...

[Bu *manipülatif* değil mi?](#act4_alone_skills_manipulative)

[Bu bizi *daha kolay manipüle edilir* yapmaz mı?](#act4_alone_skills_manipulated)

[Ya yine de başarısız olursak?](#act4_alone_skills_fail)

# act4_alone_skills_manipulative

`bb({ eyes:"suspect" });`

b: Kurbanlarının duygularını okuyabilen seri katiller de "empati"de süper değil midir?

`bb({ eyes:"annoyed" });`

b: Charles Manson da dost kazanıp insanları etkilemedi mi?

`hong({ eyes:"annoyed", body:"chin" });`

h: Yok, haklısın.

h: İnsanlara *gerçekten* değer vermiyorsak "sosyal beceriler" hiçbir şey ifade etmez.

`hong({ body:"normal" });`

h: Kısacası, ^öküz^ olma yeter.

`bb({ eyes:"annoyed", mouth:"smile" });`

b: Tam duvarlık motivasyon sözü oldu bu.

`hong({ body:"shrug", mouth:"narrow" });`

h: “^Öküz^ Olma™”

(#act4_something_else)

# act4_alone_skills_manipulated

`bb({ eyes:"angry" })`

b: Kapı paspasına döneriz; millet üstümüzde tepinirken biz "Lütfen" ve "Teşekkürler" der dururuz!

`bb({ mouth:"scream", eyes:"scream" })`

b: O kadar çok el etek öperiz ki ağzımız ayakkabı boyasına bulanır!

```
bb({ mouth:"normal", eyes:"normal" });
hong( body:"chin" });
```

h: Yok, haklısın. "Sosyal beceri" sadece başkalarını memnun etmek değil, *sınır* koymayı da bilmektir.

`hong( body:"one_up" });`

h: Evimizi ayakta tutacak duvarlarımız yoksa başkalarını evimize davet edemeyiz.

```
hong( eyes:"angry", mouth:"narrow" });
bb( eyes:"annoyed", mouth:"smile" });
```

h: Ayrıca... o ayakkabı boyası hayali de... *ıy??*

(#act4_something_else)

# act4_alone_skills_fail

`bb({ eyes:"annoyed" });`

h: Başarısız olabiliriz. Hatta kesin *olacağız*.

```
bb({ eyes:"normal" });
hong({ eyes:"surprise", body:"shrug" });
```

h: Ve sorun değil! Yeni bir şeyi öğrenen herkes başta bocalar!

`hong({ body:"normal", eyes:"normal" });`

h: O zaman birlikte düşe kalka öğrenelim, olur mu?

`bb({ eyes:"normal_r" });`

b: Olur herhâlde... en kötü senaryoda şehri terk edip yeni kimlik çıkarırız.

`bb({ eyes:"normal" });`

h: Evet, bu aralar iki bitcoin'e halloluyormuş galiba.

(#act4_something_else)

# act4_alone_experiment

```
hong({ body:"one_up" });
bb({ eyes:"normal" });
```

h: Küçük deneyler yapabiliriz!

`hong({ body:"chin" });`

h: Bir arkadaşa takılalım diye mesaj atabilir, eski bir dostla görüşebilir, hatta sadece kahvecideki baristayla sohbet edebiliriz.

`hong({ body:"normal" });`

h: Sanırım tahmin ettiğimizden daha sevilesi olduğumuzu görebiliriz.

`bb({ eyes:"annoyed" });`

[Ya bunlar küçük, ucuz "zaferler"se?](#act4_alone_experiment_cheap)

[Ya başkalarına yük olursak?](#act4_alone_experiment_burden)

[Ama havadan sudan konuşmak *gerçek* biz değiliz ki!](#act4_alone_experiment_real_us)

# act4_alone_experiment_real_us

`bb({ eyes:"sad" });`

b: Yüzeysel bir gülümseme takınırsak kimseyle gerçekten bağ kuramayız,

`bb({ eyes:"super_sad" });`

b: *Ama* içimizi açarsak, insanlar tüm o karmakarışık hâlimizi görecek!

`hong({body:"chin", mouth:"narrow", MOUTH_LOCK:true})`

h: ...

```
hong({body:"normal", mouth:"normal"});
bb({eyes:"normal"});
```

h: Sırtüstü yat.

b: Ne.

`hong({body:"hands_1"})`

h: Köpekler sevgi ve güven göstermek istediklerinde karınlarını açarak kendilerini savunmasız bırakırlar.

`hong({body:"one_up"})`

h: Belki *henüz* bu kadar açılacak kadar güvende hissetmiyoruz ama yeterince pratikle,

`hong({body:"normal", eyes:"surprise"})`

h: Bir gün insanlara gerçek bizi gösterebiliriz; tüm karmaşamızla, tüm insanlığımızla.

```
hong({eyes:"normal"});
bb({ eyes:"super_sad", mouth:"smile", body:"chest" });
```

b: Ödül maması verirsen sırtüstü yatarım.

`bb({ eyes:"normal", mouth:"normal" });`

h: Hayır.

(#act4_something_else)


# act4_alone_experiment_cheap

b: Baristaya "selam" demek Sosyal Kelebek Olimpiyatları'nda altın madalya sayılmaz pek.

```
hong({ body:"point", eyes:"surprise" });
bb({ eyes:"normal" });
```

h: *Bizim* için sayılır!

`hong({ body:"one_up", eyes:"annoyed" });`

h: Sosyal arenada tüy sıklet bile değiliz; bildiğin... kuark sıkletiz.

`hong({ body:"normal", eyes:"normal" });`

h: Küçük, ucuz zaferlerle başlamamız gerekiyorsa öyle olsun. 1000. basamaktan önce 1. basamağa çıkmak gerek.

b: Evet! Belki "Selam" dedikten sonra bir üst seviyeye geçip şöyle deriz...

`bb({ body:"two_up", mouth:"smile", eyes:"smile_u" });`

b: *"Nasılsınız?"*

`hong({ body:"shrug", mouth:"smile", eyes:"surprise_l" });`

h: *"Teşekkürler, size de!"*

(#act4_something_else)

# act4_alone_experiment_burden

`bb({ eyes:"suspect_r" })`

b: Belki barista sadece kahvesini yapmak istiyordur; sosyal becerilerimiz berbat mı diye *denek* olmak istemiyordur.

`bb({ eyes:"annoyed" })`

h: Eh, eğer gerçekten yük olduğumuzu fark edersek...

```
hong({ eyes:"surprise" });
bb({ eyes:"normal" });
```

h: Bunu bilmek de iyi olur!

`hong({ eyes:"normal" });`

h: O zaman insanlara neyin rahatsız edip etmediğini önceden sormayı, başkalarının sınırlarını bilip saygı duymayı öğreniriz.

```
hong({ eyes:"annoyed_l", mouth:"narrow" });
bb({ eyes:"annoyed", mouth:"smile" });
```

h: Bilirsin işte, rehberlik broşürlerinde gördüğümüz o "kişilerarası beceriler" ^zırva^larını.

(#act4_something_else)



# act4_bad

```
_.a4_talked_about_bad = true;
_.a4_fears_discussed += 1;
```

`bb({ eyes:"annoyed_r" })`

b: Ahlaki ihtiyaçlarını, daha iyi bir insan olma dürtünü savunmak istiyorum,

`bb({ eyes:"sad_d" })`

b: Ama sanki en derinde, özümüzde... bozuk gibiyiz.

`bb({ body:"two_up", eyes:"angry" })`

{{if _.INJURED}}
b: Ve bana sorunlu *olmadığımızı* söyleme. *Çatıdan* atladık.
{{/if}}

{{if !_.INJURED}}
b: Ve bana sorunlu *olmadığımızı* söyleme. Az kalsın *çatıdan* atlıyorduk.
{{/if}}

`bb({ body:"normal", eyes:"sad" })`

{{if _.a4_fears_discussed==1}}
b: Bilmem, hep *benim* ne diyeceğimi seçtiğim yeter. *Sen* ne diyorsun, insan?
{{/if}}

{{if _.a4_fears_discussed==2}}
b: Söz yine sende, insan. Sen ne düşünüyorsun?
{{/if}}

{{if _.a4_fears_discussed==3}}
b: Başka bir fikrin var mı, insan?
{{/if}}

`Game.OVERRIDE_CHOICE_SPEAKER = "h"`

[Demek bozuğuz. Kendimizi onaralım.](#act4_bad_fix)

[Demek bozuğuz. Bunu kabullenelim.](#act4_bad_accept)

[Teşekkür ederim.](#act4_thanks) `_.thanks_for = "ahlaki bütünlüğümü";`

# act4_bad_fix

```
bb({eyes:"normal"});
hong({body:"chin"});
```

h: Yavaş yavaş daha iyi alışkanlıklar edinebilir, hayatımızı değerlerimizle uyumlu hâle getirebiliriz,

`hong({body:"one_up"});`

h: Gerekirse profesyonel yardım da alabiliriz; bir terapist veya danışmandan.

`hong({body:"normal"});`

h: Kendimizi onarmanın yolları var.

[Ya hepsini düzeltemezsek?](#act4_bad_fix_cant)

[Ya *fazla* düzeltirsek?](#act4_bad_fix_too_much)

[Profesyonel yardıma paramız yetmez.](#act4_bad_fix_afford)

# act4_bad_fix_cant

`hong({eyes:"annoyed"});`

h: Yok, haklısın galiba.

h: Her şeyi düzeltemeyiz.

`bb({mouth:"scream", eyes:"scream_sad"});`

b: Ahhh biliyordum, sonsuza dek bozuk kalacağız!

`hong({eyes:"surprise"});`

h: Ama en azından *daha az* bozuk olabiliriz.

```
bb({mouth:"normal", eyes:"annoyed"});
hong({eyes:"sad", mouth:"smile"});
```

h: Yara izleri zamanla iyileşir ama tamamen geçmez. Ve bu sorun değil.

`bb({eyes:"annoyed_r"});`

b: Öyle galiba. Hem zaten,

```
Game.FORCE_TEXT_Y = 460;
Game.clearText();
publish("act4-sexy", [true]);
```

b: Yara izleri *çekicidir.*

```
Game.FORCE_TEXT_Y = -1;
Game.clearText();
publish("act4-sexy", [false]);
bb({body:"chest", mouth:"smile_talk", MOUTH_LOCK:true, eyes:"sexy"}, 0);
hong({eyes:"normal", mouth:"normal"}, 0);
```

h: Lütfen bunu yapma.

(#act4_something_else)

# act4_bad_fix_too_much

`bb({ eyes:"angry_d" })`

b: Bunu itiraf etmek garip geliyor ama... bir yanım bu bozukluğa sahip olmayı *istiyor*.

`bb({ eyes:"angry" })`

b: Yani o olmazsa *sıkıcı* biri olmaz mıyız?

`bb({ eyes:"sad_r", body:"one_up" })`

b: Bu bozukluk olmadan sanatımız yavan ve sıradan olmaz mı?

`bb({ eyes:"sad_u", body:"two_up" })`

b: Bu bozukluk olmadan, aynı sorunu yaşayan arkadaşlarımızla bağ kuramaz hâle gelmez miyiz?

`bb({ eyes:"sad", body:"chest" })`

b: Hayattan bir gün memnun olursak, büyük işler başarmak için kendimizi zorlamayı bırakmaz mıyız?

`hong({ MOUTH_LOCK:true })`

h: ...

h: Eğer "korkularımızın tükenmesinden" bile korkuyorsak...

h: Korkularımızın tükeneceğini pek sanmıyorum.

`bb({ eyes:"smile_u", body:"normal", mouth:"smile" })`

b: A, doğru ya! Oh be! Ne büyük rahatlama!

(#act4_something_else)

# act4_bad_fix_afford

`bb({ body:"one_up", eyes:"sexy", mouth:"normal" })`

b: "Doktor, sırf bana *bu size ne hissettirdi?* diye sormanız için saatlik dünya para ödemekten kaygı duyuyorum."

`bb({ body:"paw", eyes:"closed", mouth:"narrow" })`

b: "Hımm. Peki bu size ne hissettiriyor?"

```
bb({ body:"normal", eyes:"normal", mouth:"normal" });
hong({ eyes:"sad" });
```

h: Yok, bu son derece makul bir endişe.

`hong({ eyes:"annoyed", mouth:"sad" });`

h: Ve ruh sağlığı hizmetlerinin pek çok kişi için ulaşılabilir olmaması gerçekten üzücü.

`hong({ eyes:"normal", mouth:"normal" });`

h: Yine de uygun fiyatlı ya da ücretsiz seçenekler var:

`hong({ body:"chin" })`

h: Destek grupları, çevrim içi terapi, öğrenci ve sivil toplum sağlık merkezleri...

`hong({ body:"hands_1" })`

h: Meditasyon, düzenli uyku, arkadaşlarla sık sohbet etmek, yeni şeyler öğrenmek gibi alışkanlıklar edinmek...

`hong({ body:"hands_2" })`

h: Kütüphaneden kanıta dayalı psikoterapiler için çalışma kitapları ödünç almak...

`hong({ body:"one_up" })`

h: Bu oyunun sonunda tam bir kaynak listesi bile var!

```
hong({ body:"normal" });
bb({ eyes:"annoyed", mouth:"narrow" });
```

b: Eh, dördüncü duvar da *bayağı* çabuk yıkıldı.

`hong({ body:"point" });`

h: Bazı şeyler anlatı kurallarından daha önemlidir. Ruh sağlığı gibi.

(#act4_something_else)


# act4_bad_accept

```
bb({ eyes:"normal" });
hong({ eyes:"normal_l", body:"one_up", mouth:"narrow" });
```

h: Yani terapistler öyle demiyor mu? Olumsuz olanlar dâhil tüm duygularını kabullen?

```
bb({ eyes:"annoyed" });
hong({ eyes:"normal", body:"normal", mouth:"normal" });
```

b: Bir dakika.

[*Pes etmek* anlamında mı "kabullenmek"?](#act4_bad_accept_give_up)

[*Onaylamak* anlamında mı "kabullenmek"?](#act4_bad_accept_approve)

[*Kelimesi kelimesine inanmak* anlamında mı?](#act4_bad_accept_literally)

# act4_bad_accept_give_up

`bb({ eyes:"angry", body:"one_up" });`

b: Sence Martin Luther King "Tüh, otobüsün önüne oturamıyoruz, hadi bunu *kabullenelim*" mi demişti?

`bb({ eyes:"angry_r", body:"two_up" });`

b: Kişisel Gelişim Endüstrisi neden beyaz bayrak çekmeyi *derin bir bilgelik* sanıyor?

`bb({ eyes:"annoyed", body:"normal" });`

h: Bence terapistler "kabullen" derken şunu kastediyor: kötü şeylerin var olduğunu ve değişmesinin zor olduğunu fark etmek,

h: Ama değişim kararlılığından vazgeçmek değil.

`bb({ eyes:"suspect" });`

b: O zaman terapistler *kabullenmek* değil, *farkında olmak* demeli.

`hong({ body:"chin", eyes:"annoyed" });`

h: Evet, düşününce "kabullenmek" biraz kafa karıştırıcı.

`bb({ eyes:"closed", mouth:"narrow" });`

b: Bak, bunun *farkındayım* işte.

(#act4_something_else)

# act4_bad_accept_approve

`bb({ eyes:"angry" });`

b: Sanki bozuk olmamız *iyi* bir şeymiş gibi mi? Hayır!

`bb({ eyes:"angry_r", body:"one_up" });`

b: Ruhsal hastalıkları romantikleştiren şu Hollywood senaristleri de tam saçmalıyor!

`bb({ eyes:"angry", body:"two_up" });`

b: Ruhsal bir bozukluğa sahip olmak *berbat!* İnsanların *hayatını* çalıyor! Bunu niye "kabullenelim"?!

`bb({ body:"normal" });`

h: Bence terapistler duygularımızı "kabullen" derken onlara karşı sabırlı olmayı kastediyor.

```
hong({ body:"one_up" });
bb({ eyes:"normal" });
```

h: Bataklıkta çırpınmanın seni daha hızlı batırması ve çözümün sabırla düz yatmak olması gibi,

`hong({ eyes:"surprise" });`

{{if _.INJURED}}
h: Seninle, yani korkumla savaşmak beni çatıdan atlamaya sürükledi.
{{/if}}

{{if !_.INJURED}}
h: Seninle, yani korkumla savaşmak az kalsın beni çatıdan atlamaya sürüklüyordu.
{{/if}}

`hong({ body:"normal", eyes:"normal" });`

h: Oysa çözüm şu an yaptığımız şey; savaşmak değil, sabırla yan yana durmak.

`bb({ eyes:"annoyed" });`

b: O zaman "kabullenmek" gibi sorunlu bir kelime yerine *bunu* söylesinler.

`hong({ body:"chin", eyes:"annoyed" });`

h: Evet, düşününce "kabullenmek" kelimesi pek iyi değil.

`bb({ eyes:"closed_annoyed", mouth:"narrow" });`

b: "Kabullenmek"i kabullenmiyorum.

(#act4_something_else)

# act4_bad_accept_literally

`bb({ eyes:"sad", body:"one_up" });`

b: Ama beni kelimesi kelimesine ciddiye almaman gerektiğini zaten *biliyoruz*!

`bb({ eyes:"sad_u", body:"two_up" });`

b: Bütün *mesele*, sana yardım etmek isteyip bunu kelimelere dökmekte berbat olmam!

`bb({ eyes:"sad", body:"normal" });`

h: Bence terapistler duygularını "kabullen" derken "onlarla savaşma ya da onları görmezden gelme" demek istiyor.

`hong({ eyes:"surprise", body:"one_up" });`

h: Seni dinlemek, seninle *birlikte* çalışmak ama söylediklerini %100 mutlak gerçek sanmamak.

```
hong({ eyes:"normal", body:"normal" });
bb({ eyes:"annoyed", mouth:"normal" });`
```

b: O zaman terapistler "kabullenmek" gibi muğlak ve kafa karıştırıcı bir kelime yerine *bunu* söylesinler.

`hong({ body:"chin", eyes:"annoyed" });`

h: Sanırım onlar da kelimeleri kullanmakta pek iyi değil.

(#act4_something_else)




# act4_something_else

```
bb({ body:"normal", mouth:"normal", eyes:"normal" });
hong({ body:"normal", mouth:"normal", eyes:"normal" });
```

{{if _.a4_fears_discussed==1}}
h: Neyse, konuşmak istediğin başka bir şey var mı?
{{/if}}

{{if _.a4_fears_discussed==2}}
h: Peki, o dertli yüreğinde başka ne var?
{{/if}}

{{if _.a4_fears_discussed==3}}
(#act4_something_else_2)
{{/if}}

{{if _.a4_talked_about_harm!=true}}
[Zarar göreceğiz diye korkuyorum.](#act4_harm)
{{/if}}

{{if _.a4_talked_about_alone!=true}}
[Yalnız kalacağız diye korkuyorum.](#act4_alone)
{{/if}}

{{if _.a4_talked_about_bad!=true}}
[Kötü biriyiz diye korkuyorum.](#act4_bad)
{{/if}}

[Yok, şimdilik iyiyim.](#act4c_prelude)

# act4_something_else_2

h: Tamam, sanırım artık tüm korkularımızı konuştuk.

b: Evet, zaten sadece üç korku var.

h: Aynen, tam üç tane.

b: Ne tesadüf.

(#act4c)

# act4c_prelude

h: Güzel sohbetti, ekip.

(#act4c)

# act4c

```
Game.clearText();
music(null,{fade:3});
bb({body:"normal", eyes:"normal", mouth:"normal", MOUTH_LOCK:true},0);
hong({body:"normal", eyes:"normal", mouth:"normal"},0);
```

b: ...

`hong({MOUTH_LOCK:true},0)`

h: ...

`bb({eyes:"annoyed_d"})`

b: Bu bir *oyun* değil, biliyorsun değil mi?

`bb({eyes:"angry_d", body:"one_up"})`

b: Duygularınla sağlıklı bir ilişki kurmak ekrandaki düğmelere tıklamak kadar basit değil.

`bb({eyes:"sad", body:"normal"})`

b: Gerçekten anlaşabilir *miyiz?*

b: Bir ekip gibi birlikte çalışabilir *miyiz?*

`hong({eyes:"sad", body:"one_up"})`

h: Şey,

```
hong({eyes:"surprise_l"});
bb({eyes:"normal"});
```

a: Ş-şey, affedersin...

```
Game.clearText();
publish("act4-in-2");
music('campus', {volume:0.5, fade:1});
```

(...2101)

(#act4d)

# act4d

`Game.WORDS_HEIGHT_BOTTOM = 221;`

`publish("act4", ["alshire", 0]);`

a: Ö-öğ-öğle yemeğinde yanına oturmamın bir sakıncası var mı?

`publish("act4", ["alshire", 1]);`

{{if _.TOP_FEAR=="harm"}}
s: Hoşlandığın kişi *bu* mu? Niye psikopat seri katil gibi tek başına oturuyor?
{{/if}}

{{if _.TOP_FEAR=="alone"}}
s: Hoşlandığın kişiye yanına oturabilir miyim diye mi soruyorsun? Ne kadar *muhtaç* duyulduğumuzun farkında mısın?!
{{/if}}

{{if _.TOP_FEAR=="bad"}}
s: Hoşlandığın kişi *bu* mu? Huzurunu ve sessizliğini böldük! Tam bir yüküz!
{{/if}}

`publish("act4", ["alshire", 2]);`

a: Y-yani... istemezsen sorun değil, ben sadece...

`publish("act4", ["alshire", 3]);`

`Game.OVERRIDE_CHOICE_SPEAKER = "h2"`

[Bir dakika, seni partide görmemiş miydim?](#act4d_recognition) `publish("act4", ["hong_to_alshire",1])`

[Olur, tabii! Gel otur.](#act4d_yes) `publish("act4", ["hong_to_alshire",2])`

[Kusura bakma, şu an biraz yalnız kalmam gerek.](#act4d_no) `publish("act4", ["hong_to_alshire",8])`

# act4d_recognition

`publish("act4", ["hong_to_alshire",2]);`

h2: Evet, koltuktaydın! Gittiğim ilk partide...

`publish("act4", ["hong_to_alshire",10]);`

{{if _.a2_ending=="fight"}}
h2: Hani panik atak geçirip ev sahibine yumruk attığım yerde.
{{/if}}

{{if _.a2_ending=="flight"}}
h2: Hani panik atak geçirip ağlayarak kaçtığım yerde.
{{/if}}

```
publish("act4", ["hong_to_alshire", 0]);
publish("act4", ["bb_to_alshire", _.INJURED ? 3 : 1]);
```

b: Dur insan, onu rahatsız ediyor olabiliriz.

```
publish("act4", ["hong_to_alshire", 3]);
publish("act4", ["bb_to_alshire", _.INJURED ? 2 : 0]);
```

h2: A, seni zor durumda bırakmak istemem!

`publish("act4", ["hong_to_alshire",4]);`

h2: Sadece tanıdık, samimi bir yüzü hatırladım o kadar.

```
publish("act4", ["hong_to_alshire",5]);
publish("act4", ["alshire", 4]);
```

{{if _.TOP_FEAR=="harm"}}
s: AHHHHH BİLİYORDUM! TEHLİKELİ, PANİK ATAKLI BİR PSİKOPAT BU!
{{/if}}

{{if _.TOP_FEAR=="alone"}}
s: AAHHH İLK İZLENİMİMİZ "TRAVMAMA TANIK OLDU" OLDU! YANİ BİZDEN NEFRET EDİYOR!
{{/if}}

{{if _.TOP_FEAR=="bad"}}
s: AAAHHH BİRİNE TRAVMATİK BİR OLAYI HATIRLATTIK. VARLIĞIMIZ BİLE BAŞKALARINI İNCİTİYOR.
{{/if}}

(#act4e)

# act4d_yes

```
publish("act4", ["hong_to_alshire", 5]);
publish("act4", ["bb_to_alshire", _.INJURED ? 3 : 1]);
```

b: Dur insan, rahatsız olmuş gibi görünüyor.

```
publish("act4", ["hong_to_alshire", 6]);
publish("act4", ["bb_to_alshire", _.INJURED ? 2 : 0]);
```

h2: Şey, hiç baskı yok tabii!

`publish("act4", ["hong_to_alshire", 4]);`

h2: Yani istersen buraya oturabilirsin demek istedim.

```
publish("act4", ["hong_to_alshire", 5]);
publish("act4", ["alshire", 4]);
```

{{if _.TOP_FEAR=="harm"}}
s: *FAZLA* DOST CANLISI DAVRANIYOR! SERİ KATİL TED BUNDY GİBİ!
{{/if}}

{{if _.TOP_FEAR=="alone"}}
s: SADECE KİBARLIK YAPIYOR! KİMSE BİZİMLE *GERÇEKTEN* YAKIN OLMAK İSTEMEZ!
{{/if}}

{{if _.TOP_FEAR=="bad"}}
s: AHHH İNSANLARI HEP TUHAF HİSSETTİRİYORUZ! YERYÜZÜNDE BİR LEKEYİZ!
{{/if}}

(#act4e)

# act4d_no

```
publish("act4", ["hong_to_alshire", 9]);
publish("act4", ["bb_to_alshire", _.INJURED ? 3 : 1]);
```

b: Dur insan, onu rahatsız ediyor olabiliriz.

```
publish("act4", ["hong_to_alshire", 3]);
publish("act4", ["bb_to_alshire", _.INJURED ? 2 : 0]);
```

h2: Şey, kabalık etmek istemem!

`publish("act4", ["hong_to_alshire", 6]);`

h2: Sadece duygularımı sindirmek için biraz zamana ihtiyacım var. Lütfen kişisel algılama.

```
publish("act4", ["hong_to_alshire", 7]);
publish("act4", ["alshire", 4]);
```

{{if _.TOP_FEAR=="harm"}}
s: NE SAPKIN, KARANLIK DÜŞÜNCELERİ SİNDİRİYOR ACABA?! BU PSİKOPATIN KALBİNDE NE KARANLIK ARZULAR VAR?!
{{/if}}

{{if _.TOP_FEAR=="alone"}}
s: KİŞİSEL OLARAK REDDEDİLDİK! ASLA SEVİLMEYECEĞİZ!
{{/if}}

{{if _.TOP_FEAR=="bad"}}
s: DUYGUSAL SÜRECİNİ BÖLDÜK! ARTIK SONSUZA DEK TRAVMATİZE OLACAK VE HEPSİ BİZİM SUÇUMUZ!
{{/if}}

(#act4e)

# act4e

```
Game.WORDS_HEIGHT_BOTTOM = 195;
publish("act4", ["alshire", 6]);
```

s: KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ KAÇ

```
Game.clearText();
publish("act4", ["hong_to_alshire", 0]);
publish("act4", ["alshire", 10]);
sfx("pop");
```

(...1001)

```
publish("act4", ["alshire", 11]);
sfx("alshire_run");
```

(...2601)

```
publish("act4-out-3");
Game.WORDS_HEIGHT_BOTTOM = -1; /* reset */
```

(...1201)

`publish("act4-jumpcut-hong");`

h: Hı. Tuhaftı. Kafasında neler dönüyordu acaba.

`publish("act4", ["hong_closer", 2]);`

h: Neyse, sen ne diyordun?

```
publish("act4", ["hong_closer", 1]);
publish("act4", ["bb_closer", 6]);
```

b: Eee, unuttum? Ekip ve çalışmakla ilgili bir şeydi galiba?

```
publish("act4", ["bb_closer", 0]);
publish("act4", ["hong_closer", 3]);
```

h: ¯\_(ツ)_/¯

```
publish("act4", ["hong_closer", 1]);
publish("act4", ["bb_closer", 4]);
```

b: Duygularınla "barış" yapmalısın derler, sanki duyguların birer *savaş suçlusuymuş* gibi.

`publish("act4", ["bb_closer", 7]);`

b: Ama ben sadece barışmaktan *fazlasını* istiyorum! *Müttefik* olalım istiyorum!

`publish("act4", ["bb_closer", 3]);`

b: İyi bir bekçi köpeği olmak istiyorum. Nasıl ki açlık ve susuzluk fiziksel ihtiyaçlarının alarmıysa,

`publish("act4", ["bb_closer", 8]);`

b: Ben de *psikolojik* ihtiyaçlarının alarmı olmak istiyorum; güvenlik, aidiyet ve iyilik ihtiyaçlarının.

`publish("act4", ["bb_closer", 1]);`

b: Ama... işimde berbatım, bu yüzden beni eğitmene ihtiyacım var.

`publish("act4", ["bb_closer", 4]);`

b: Ne "her zaman haklıyım" ne de "her zaman mantıksız". Sadece... elimden geleni yapıyorum. O yüzden lütfen,

`publish("act4", ["bb_closer", 30]);`

b: Sana yardım etmeme yardım et!

`publish("act4", ["bb_closer", 6]);`

b: Gerçi yaşlı bir köpeğe yeni numaralar öğretmek biraz zaman *alacak*. Belki *yıllar.*

`publish("act4", ["bb_closer", 3]);`

b: Bazen de tökezleyeceğim, eski alışkanlıklarıma döneceğim.

`publish("act4", ["bb_closer", 2]);`

b: Gölgelere havlayacağım. Seni kelimelerle korkutacağım. Hatta zihnine bazı rahatsız edici görüntüler bile getireceğim.

`publish("act4", ["bb_closer", 9]);`

b: Özür dilerim! Barınaktan çıkmış hırpalanmış bir köpeğim ben! Hırpalanmış köpekler bazen yatağına pisler!

`publish("act4", ["bb_closer", 4]);`

b: Ama bana karşı sabırlı olursan... ve sadece yanımda oturup kalırsan...

`publish("act4", ["bb_closer", 8]);`

b: Belki bu kurdu evcilleştirebilirsin.

`publish("act4", ["bb_closer", 0]);`

`Game.clearText();`

(...1000)

`Game.OVERRIDE_CHOICE_SPEAKER = "h"`

[Aferin sana, iyi köpek.](#act4f-pat-bb) `Game.OVERRIDE_CHOICE_SPEAKER = "h"; publish("act4", ["hong_closer", 2]);`

`Game.OVERRIDE_CHOICE_SPEAKER = "b"`

[Aferin sana, iyi insan.](#act4f-pat-hong) `Game.OVERRIDE_CHOICE_SPEAKER = "b"; publish("act4", ["bb_closer", 8]);`

# act4f-pat-hong

```
Game.clearText();
publish("hide_tabs");
Game.FORCE_CANT_SKIP = true;
music(null,{fade:0.5});
sfx("youbothwin");
```

```
publish("act4", ["hong_closer", 4]);
publish("act4", ["bb_closer", 13]);
```

(...501)

`publish("act4", ["bb_closer", 14]);`

(...501)

`publish("act4", ["bb_closer", 13]);`

(...501)

`publish("act4", ["bb_closer", 14]);`

(...501)

`publish("act4", ["bb_closer", 13]);`

(...501)

`publish("act4", ["bb_closer", 14]);`

(...6501)

`publish("act4", ["bb_closer", 15]);`

(...1001)

(#act4f)

# act4f-pat-bb

```
Game.clearText();
publish("hide_tabs");
Game.FORCE_CANT_SKIP = true;
music(null,{fade:0.5});
sfx("youbothwin");
```

```
publish("act4", ["hong_closer", 4]);
publish("act4", ["bb_closer", 10]);
```

(...501)

`publish("act4", ["bb_closer", 11]);`

(...501)

`publish("act4", ["bb_closer", 10]);`

(...501)

`publish("act4", ["bb_closer", 11]);`

(...501)

`publish("act4", ["bb_closer", 10]);`

(...501)

`publish("act4", ["bb_closer", 11]);`

(...6501)

`publish("act4", ["bb_closer", 12]);`

(...1001)

(#act4f)

# act4f

```
Game.FORCE_CANT_SKIP = false;
publish("act4", ["bb_closer", 16]);
publish("act4", ["hong_closer", 5]);
```

{{if _.fifteencigs}}
b: AAAAA HÂLÂ YALNIZ YEMEK YİYORSUN ON BEŞ SİGARA AAAAA
{{/if}}

{{if _.parasite}}
b: AAAAA YEMEK YERKEN HÂLÂ ÜRETKEN DEĞİLSİN TOPLUM PARAZİTİYİZ AAAAA
{{/if}}

{{if _.whitebread}}
b: AAAAA YİNE BEYAZ EKMEK YİYORSUN AAAAA
{{/if}}

```
publish("act4", ["bb_closer", 18]);
publish("act4", ["hong_closer", 6]);
sfx("yaps", {volume:0.6});
Game.FORCE_CANT_SKIP = true;
Game.WORDS_HEIGHT_BOTTOM = 205;
Game.FORCE_TEXT_DURATION = 90;
Game.FORCE_NO_VOICE = true;
```

b: HAV HAV HAV HAV HAV

(#credits)

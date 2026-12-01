# act3

```
SceneSetup.act3();
Game.WORDS_HEIGHT_BOTTOM = 205;
sfx("cheers");
```

r: Şerefe!

```
publish("act3",["roofhunter",1]);
publish("act3",["roofhong",1]);
sfx("drinking");
```

(...4001)

```
publish("act3-alpha", ["dizzyhunter",1]);
publish("act3-alpha", ["dizzyhong",1]);
publish("act3",["roofhunter",3]);
publish("act3",["roofhong",3]);
```

h2: *Ah,* tam isabet!

```
publish("act3",["roofhunter",2]);
publish("act3",["roofhong",2]);
```

r: Biliyor musun ufaklık...

```
publish("act3",["roofhunter",3]);
publish("act3",["roofhong",6]);
```

h2: Daha doğrusu, tam sol ve sağ amigdalama isabet etti.

```
publish("act3",["roofhunter",8]);
publish("act3",["roofhong",5]);
```

r: Bana gençliğimi hatırlatıyorsun. Kafamdaki hayvanın bana işkence ettiği günleri.

```
publish("act3",["roofhunter",9]);
publish("act3",["roofhong",2]);
```

r: Bu iyiliği devredebilmek harika; benimkini öldürdüğüm gibi senin canavarını da yok etmene yardım edeceğim.

```
publish("act3",["roofhunter",2]);
```

r: Hey, hızlı bir soru: doğruluk mu cesa--

```
publish("act3",["roofhunter",3]);
publish("act3",["roofhong",7]);
publish("act3-alpha", ["dizzyhong",0]);
```

h2: CESARET!

```
publish("act3-alpha", ["dizzyhong",1]);
publish("act3",["roofhunter",10]);
publish("act3",["roofhong",2]);
```

r: Haha! Güzel.

```
publish("act3",["roofhunter",21]);
publish("act3",["roofhong",4]);
```

r: Tamam. Aşağıdaki o bebek mavisi yüzme havuzunu görüyor musun?

```
publish("act3-alpha", ["dizzyhong",0]);
publish("act3",["roofhunter",11]);
publish("act3",["roofhong",9]);
```

h2: Evet? Altı kat aşağıdakini mi?

```
publish("act3",["roofhunter",10]);
publish("act3",["roofhong",8]);
```

r: Atla.

```
publish("act3",["roofhunter",11]);
publish("act3",["roofhong",10]);
```

h2: ...

```
publish("act3",["roofhong",11]);
```

h2: Bir dakika, ne?

```
publish("act3",["roofhong",10]);
publish("act3",["roofhunter",2]);
```

r: Hayvan sızlanmaya başladı bile, değil mi?

```
publish("act3",["roofhunter",23]);
```

r: *Ay hayıııır çok tehlikeli, sakın yapmaaaa.*

```
publish("act3",["roofhunter",22]);
```

r: Ama tam da bu yüzden ölüme meydan okuyan heyecanlar lazım! Çılgınca parti! Carpe diem! Sabaha kadar ^dağıt^, #YOLO!

```
publish("act3",["roofhunter",10]);
```

r: O hayvana zırlamalarını *^zerre^* umursamadığımızı göster! Atla.

```
publish("act3",["roofhunter",11]);
publish("act3",["roofhong",13]);
```

h2: Şey, ama bazen, hani... korkunun da bir bildiği vardır...

```
publish("act3",["roofhunter",5]);
publish("act3",["roofhong",12]);
music(null, {fade:2});
```

r: ...

```
publish("act3-alpha", ["dizzyhunter",0]);
publish("act3",["roofhunter",6]);
publish("act3",["dd",1]);
```

r: Pardon da, kötü hissetmenin *iyi* olduğunu savunan o "McFarkındalık" propagandasına mı kandın?

```
publish("act3",["roofhunter",17]);
```

r: Bu dünyayı yöneten ^alçaklar^ geri kalan *bizlere* kaygı ve depresyon yüklüyor,

```
publish("act3",["roofhunter",18]);
```

r: Sonra da TED konuşmalarıyla ^canımıza okunmasını^ "kabullenmemizi", kafamızdaki o sadist iblisi "kucaklamamızı" söylüyorlar!

```
publish("act3",["roofhunter",6]);
```

r: Ufaklık, o hayvanın bizim gibilerin canını *yaktığını* *sen* de biliyorsun. Bize *işkence* ediyor.

```
publish("act3",["roofhunter",19]);
```

r: O bizim dostumuz değil. Kuduz bir canavar; ya *uyuşturulması* gerekir,

```
publish("act3",["roofhunter",20]);
```

r: Ya da *kafasına bir kurşun sıkılması*.

```
publish("act3",["roofhunter",27]);
```

r: Yoksa onun kazanmasına izin vermiş olursun.

```
publish("act3",["roofhunter",31]);
publish("act3",["roofhong",14]);
publish("act3",["dd",2]);
```

h2: Hayır. Yanılıyorsun.

```
publish("act3",["roofhunter",13]);
publish("act3",["roofhong",15]);
music('battle_dark', {volume:1.0}, function(){
	music('battle_dark_loop');
});
```

h2: Kazanmasına izin vermeyeceğim.

```
publish("act3",["roofhunter",25]);
publish("act3-alpha", ["roofhong",0]);
publish("act3-alpha", ["transition",1]);
publish("act3",["dd",6]);
```

r: ^Helal^ be! Sana inanıyorum canım! Gebert onu! <3

(#act3a)



# act3a

```
Game.clearText();
publish("act3-out");
Game.WORDS_HEIGHT_BOTTOM = -1; /* reset */
_.act3_bb_body = 1;
```

(...1500)

```
publish("hp_show");
```

b: hayır hayır hayır hayır hayır

n: BU BÖLÜMÜN İKİ OLASI SONU VAR. BİRİ *ÇOK, AMA ÇOK KÖTÜ.*

b: HAYIR HAYIR HAYIR HAYIR HAYIR HAYIR HAYIR HAYIR

n: AKILLICA SEÇ. İNSANINI KORU

`bb({ eyes:"oh_crap", mouth:"normal_talk", MOUTH_LOCK:true });`

b: AAAAAAAAAAAAAAAAAA

`bb({ mouth:"normal" });`

n: İYİ ŞANSLAR

```
Game.clearText();
bb({ eyes:"start" });
```

[İnsan, burada gerçekten ÖLEBİLİRSİN!](#act3a_harm) `Game.OVERRIDE_CHOICE_LINE=true`

[Bu aptalca ve kendini mahvetmek!](#act3a_bad) `Game.OVERRIDE_CHOICE_LINE=true`

[Bu kaçıklar senin gerçek dostun değil!](#act3a_alone) `Game.OVERRIDE_CHOICE_LINE=true`

# act3a_harm

`bb({ MOUTH_LOCK:true, mouth:"normal_talk" });`

b: İ--

(#act3a_after)

# act3a_alone

`bb({ MOUTH_LOCK:true, mouth:"normal_talk" });`

b: B--

(#act3a_after)

# act3a_bad

`bb({ MOUTH_LOCK:true, mouth:"normal_talk" });`

b: B--

(#act3a_after)

# act3a_after

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("32p");
_.act3_bb_body++;
```

(...2000)

```
hong({ body:"normal" });
bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });
```

h: Biliyor musun, sana inanabilirdim... tabii bunu daha önce milyon kez denememiş olsaydın.

h: Sen yalancı çobanlık yapan kurtsun.

```
bb({ eyes:"sad" });
```

`Game.OVERRIDE_CHOICE_SPEAKER = "fear_harm"`

[](#act3_fork) `_.SPECIAL_ATTACK="harm"; Game.OVERRIDE_CHOICE_LINE=true`

`Game.OVERRIDE_CHOICE_SPEAKER = "fear_alone"`

[](#act3_fork) `_.SPECIAL_ATTACK="alone"; Game.OVERRIDE_CHOICE_LINE=true`

`Game.OVERRIDE_CHOICE_SPEAKER = "fear_bad"`

[](#act3_fork) `_.SPECIAL_ATTACK="bad"; Game.OVERRIDE_CHOICE_LINE=true`


# act3_fork

```
Game.clearText();
bb({body:"special_attack"});
sfx("charging");
Game.FORCE_CANT_SKIP = true;
```

(...1001)

```
Game.FORCE_CANT_SKIP = false;
hong({body:"drink"});
bb({body:"attacked"});
attackBB("32p");
_.act3_bb_body++;
```

(...2000)

```
hong({ body:"normal" });
bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });
```

h: Bunu da denemiştin.

b: insan, lütfen...

`hong({ eyes:"look_right" });`

h: Ay *kusura bakma*, İlaç Tekelleri kendi kendimi tedavi etmemi onaylamıyormuş.

h: Bak ^sersem^, *hepimizin* ^lanet^ sesini kesmenin bir yolu var.

`hong({ body:"look_up", eyes:"look_up" });`

h: Bazıları kendini işe atar.

`hong({ body:"look_down", eyes:"look_down" });`

h: Bazıları kendini sekse, uyuşturucuya ve Facebook akışını yenilemeye atar.

`hong({ body:"normal", eyes:"look_right" });`

h: Bazıları kendini başka insanlara atar.

`hong({ eyes:"angry" });`

h: Ben de kendimi şu yüzme havuzuna atacağım.

[Sarhoşsun ve burası ALTI KAT YÜKSEKLİKTE](#act3_bad_1_harm)

[Kahretsin, teşekkürün bu mu yani?!](#act3_bad_1_insult) `bb({eyes:"angry"});`

[Tamam, kabul ediyorum. Çuvalladım.](#act3_good_1) `bb({mouth:"sorry", eyes:"sorry_down"});`

# act3_bad_1_harm

b: Suya düşsen bile yüzey gerilimi kaburgalarını kırar, *en hafifinden* beyin sarsıntısı geçirirsin!

h: Hıh.

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("32p");
_.act3_bb_body++;
```

(...2000)

```
hong({ body:"normal", mouth:"angry", eyes:"angry" });
bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });
```

h: Bir keresinde YouTube'da Rus bir adamın bunu yaptığını görmüştüm.

(#act3_bad_2)

# act3_bad_1_insult

`hong({ eyes:"look_right" });`

h: B- Pardon da, *teşekkür* mü?

`bb({ eyes:"angry" });`

b: Tam da bu yüzden *varım!* Çünkü insanlar kendini korumaya gelince hiç güvenilmez!

b: Ömrüm boyunca senin o aptal paçanı kurtarmaya çalıştım, şimdi ise gidip--

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("32p");
_.act3_bb_body++;
```

(...2000)

```
hong({ body:"normal", mouth:"angry", eyes:"angry" });
bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });
```

(#act3_bad_2)

# act3_good_1

`hong({ body:"laugh_1" })``

h: heh.

`hong({ body:"laugh_2" })``

h: hahahaha

`hong({ body:"laugh_3" })``

h: HAHAHAHAHAHA

```
bb({ eyes:"sorry"});
hong({ body:"yell_1", mouth:"yell", eyes:"blank" });
```

h: Vay CANINA, "çuvalladım" demek de yüzyılın en *^cılız^* itirafı oldu herhâlde!

`hong({ body:"yell_2" });`

h: Evet, seni kana bulanmış ^pislik^ yığını! Hem de ^fena hâlde^ çuvalladın!

`hong({ body:"normal", mouth:"angry", eyes:"angry" });`

h: Başka bir tespitin var mı, Kaptan Malum?

[Ama benden intikam almak çözüm değil!](#act3_good_1_fail_revenge) `bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });`

[Ama bu sefer *gerçekten* haklıyım!](#act3_good_1_fail_harm) `bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });`

[Canını yaktım.](#act3_good_2a)


# act3_good_1_fail_revenge

b: Duygularınla daha sağlıklı bir ilişki kurmalısın, onları içkiyle boğmak yeri--

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("32p");
_.act3_bb_body++;
```

(...2000)

```
hong({ body:"normal", mouth:"angry", eyes:"angry" });
bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });
```

(#act3_bad_2)



# act3_good_1_fail_harm

b: Lütfen o şişeyi bırak da gel--

```
hong({body:"drink"});
bb({body:"attacked"});
attackBB("32p");
_.act3_bb_body++;
```

(...2000)

```
hong({ body:"normal", mouth:"angry", eyes:"angry" });
bb({ body:"normal_"+_.act3_bb_body, mouth:"normal", eyes:"normal" });
```

(#act3_bad_2)




# act3_bad_2

`bb({ eyes:"sad" });`

b: lütfen... yapma...

h: Enerji çubuğun fena hâlde azalmış görünüyor, kurt.

h: Senin yerinde olsam, bundan sonraki sözlerimi çok dikkatli seçerdim.

`bb({ eyes:"normal" });`

[Peki. Artık seni korumuyorum.](#act3_bad_2_jump) `bb({ mouth:"ignore", eyes:"ignore" });`

[Başından beri haklıydım.](#act3_bad_2_right)

[Özür dilerim.](#act3_good_2b) `bb({mouth:"sorry", eyes:"sorry_down"});`


# act3_bad_2_jump

b: Hadi atla o zaman. Umurumdaysa ne olayım.

`hong({ eyes:"look_right", mouth:"normal", MOUTH_LOCK:true });`

h: ...

```
hong({ eyes:"less_angry", mouth:"normal" });
bb({ eyes:"ignore_oh_crap" });
```

h: Peki öyleyse. Dibine kadar.

```
bb({ mouth:"normal", eyes:"oh_crap" });
Game.OVERRIDE_TEXT_SPEED = 2;
```

b: DUR HAYIR O TERS PSİKOLOJİYDİ SÖYLEDİĞİMİN *TAM TERSİNİ* YAPMAN GEREKİYOR--

(#act3_bad_3)



# act3_bad_2_right

`bb({ eyes:"angry" });`

b: Kendini tehlikeye *atıyorsun*. Sözde arkadaşların seni *kullanıyor*. *Sen* de o sözde arkadaşlarını kullanıyorsun.

`bb({ eyes:"sad" });`

b: O yüzden lütfen, insan... neden bana inanmıyorsun?!

h: Çünkü sen hiç *bana* inanmadın.

(#act3_bad_3)


# act3_bad_2_terrible

`bb({ eyes:"angry" });`

b: Başka bekçi kurtlarının insanları onlara sabırla vakit ayırıp eğitiyor, birlikte çalışmayı *öğreniyor*,

b: Kendilerini korumaya çalışan bekçi kurtlarından nefret etmek yerine! Sen neden bir türlü--

`bb({ eyes:"normal" });`

h: ^Lanet^ olası yanlış cevap.

(#act3_bad_3)



# act3_bad_3

```
music(null);
hong({body:"drink"});
bb({body:"attacked"});
publish("bb_STOP_VIBRATING");
attackBB("100p");
```

(...2000)

```
hong({ body:"normal", mouth:"normal", eyes:"normal" });
bb({ body:"dead" });
```

(...999)

h: *"Korkulacak tek şey, korkunun kendisidir."*

`hong({ body:"look_up", mouth:"happy", eyes:"blank" });`

h: *"Takma kafana, mutlu ol!"*

`hong({ body:"normal", mouth:"normal", eyes:"normal" });`

h: Çağımızın tüm bilgeleri hemfikir: olumsuz duygular *kötüdür!*

`hong({ eyes:"less_angry" });`

h: E tabii! Adı üstünde *olumsuz!*

b: insan... lütfen...

`hong({ eyes:"normal" });`

h: Bir süre önce şöyle demiştim: “Tüm bu acıdan kurtulmak istiyorum.”

h: Dileğim gerçek oldu. Artık ne acı hissediyorum, ne korku, ne de kaygı...

h: Hiçbir şey hissetmiyorum.

`_.a3_ending = "jump";`

(#act3_end)



# act3_good_2a

`bb({mouth:"sorry", eyes:"sorry_down"});`

b: Başka hiçbir şeyin seni incitmemesine o kadar takmıştım ki, canını *benim* yaktığımı fark edemedim.

```
bb({ eyes:"sorry"});
hong({ body:"yell_2", mouth:"yell", eyes:"blank" });
```

h: YOK. ^ARTIK^.

`hong({ body:"yell_1" });`

h: ^KAHRETSİN^. Bunu anlaman gerçekten bu kadar uzun mu sürdü?!

`hong({ body:"cry", mouth:"cry", eyes:"blank" });`

h: Bizi bunca dertten kurtarabilirdin, seni koca tüylü ^sersem^. Bunu neden daha önce fark etmedin?...

`_.apologized_for_hurt = true;`

(#act3_good_2q)



# act3_good_2b

`hong({ body:"normal", mouth:"angry", eyes:"look_right" });`

h: ...*özür* diliyorsun.

`hong({ eyes:"angry", MOUTH_LOCK:true });`

h: ...

h: *Ne* için özür diliyorsun?

(#act3_good_2q)


# act3_good_2q

`bb({mouth:"sorry", eyes:"sorry"});`

{{if _.apologized_for_hurt}}
(#act3_good_2q_already_apologized)
{{/if}}

{{if !_.apologized_for_hurt}}
(#act3_good_2q_not_already_apologized)
{{/if}}


# act3_good_2q_already_apologized

`hong({ body:"normal", mouth:"angry", eyes:"less_angry" });`

[İyi bir koruyucu olamadığım için özür dilerim.](#act3_good_3_protector)

[Sana saygı duymadığım için özür dilerim.](#act3_good_3_respect)

[Özür dilerim.](#act3_good_4)


# act3_good_2q_not_already_apologized

`hong({ body:"normal", mouth:"angry", eyes:"angry" }, 0);`

[İnsanım berbat biri olduğu için özür dilerim!](#act3_bad_2_terrible) `bb({mouth:"normal", eyes:"normal"})`

[Sana saygı duymadığım için özür dilerim.](#act3_good_3_respect)

[Canını yaktığım için özür dilerim.](#act3_good_3_hurt)



# act3_good_3_protector

`bb({eyes:"sorry_down"});`

b: Görevim seni *gerçek* tehlikelere karşı uyarmaktı ama ben hep arabalara, postacıya havladım.

`bb({eyes:"sorry_up"});`

b: Gölgelere havladım. Durmadan havladım.

`bb({eyes:"sorry"});`

b: Bana ağızlık takmak istemen çok normal.

`bb({eyes:"sorry_down"});`

b: Özür dilerim.

(#act3_good_4)



# act3_good_3_respect

`bb({eyes:"sorry_down"});`

b: *Senin* sadık bekçi köpeğin olmam gerekirken, *bana* itaat etmen gerekiyormuş gibi davrandım.

`bb({eyes:"sorry_up"});`

b: Koruyucu olmakla gardiyan olmak arasında fark vardır ve ben çizgiyi aştım.

`bb({eyes:"sorry_down"});`

b: Özür dilerim.

(#act3_good_4)



# act3_good_3_hurt

`bb({eyes:"sorry_down"});`

b: Seni incinmekten korumaya o kadar takmıştım ki, seni *benim* incittiğimi hiç durup göremedim.

`bb({eyes:"sorry_up"});`

b: Kötü bir köpektim.

`bb({eyes:"sorry_down"});`

b: Özür dilerim.

(#act3_good_4)


# act3_good_4

```
music(null,{fade:3});
hong({ eyes:"less_angry", MOUTH_LOCK:true },0);
```

h: ...

```
hong({ body:"stop", mouth:"stop", eyes:"blank" });
```

h: Eh, zaten bu aptalca bir fikirdi.

h: Bunu sırf seni mahvetmek için yaptım, e, mahvettim de.

h: Bu rauntta berabere kaldık sayalım, tamam mı?

```
bb({ mouth:"sorry", eyes:"sorry" });
bb({ MOUTH_LOCK:true });
```

b: ...

b: Tamam.

h: Tamam.

n: *BERABERE*

`_.a3_ending = "walkaway";`

(#act3_end)









# act3_end

```
Game.clearText();
publish("act3-in");
publish("hp_hide");
Game.FORCE_CANT_SKIP = true;
```

{{if _.a3_ending=="walkaway"}}
(#act3_walkaway)
{{/if}}

{{if _.a3_ending=="jump"}}
(#act3_jump)
{{/if}}






# act3_walkaway

```
publish("start-walkaway-anim");
Game.WORDS_HEIGHT_BOTTOM = 205;
```

(...3501)

```
sfx("bottle_toss");
publish('hong-next');
publish("act3",["roofhunter",7]);
```

(...667)

```
publish("act3",["dd",4]);
publish("act3",["roofhunter",26]);
publish('hong-next');
sfx("concrete_step1");
```

(...667)

```
publish('hong-next');
sfx("concrete_step2");
```

(...667)

```
publish('hong-next');
publish("act3",["roofhunter",27]);
```

`Game.FORCE_CANT_SKIP = false;`

r: Hadi ama *yapma*. O hayvanın sana onca yaptığından sonra, öylece *pes mi ediyorsun?*

r: Ne oldu ufaklık? *Korktun mu?*

```
publish('hong-next');
publish("act3",["roofhunter",26]);
```

h2: Evet.

h2: Korkuyorum.

`publish('hong-next')`

h2: Ve bunda bir sorun yok!

`publish('hong-next')`

h2: Korkmakta hiçbir sorun yok.

`publish('hong-next')`

(...500)

```
Game.clearText();
Game.FORCE_CANT_SKIP = true;
```

(...1167)

```
publish('hong-next');
```

(...833)

```
publish('hong-next');
sfx("rustle2");
```

(...1333)

```
publish('hong-next');
publish("act3",["dd",5]);
publish("act3",["roofhunter",31]);
sfx("concrete_step4");
```

(...667)

```
publish('hong-next');
sfx("concrete_step1");
```

(...667)

```
publish('hong-next');
sfx("door");
```

(...1333)

```
publish('hong-next');
sfx("concrete_step2");
```

(...501)

```
publish('hong-next');
Game.FORCE_CANT_SKIP = false;
sfx("lock_door");
publish("act3",["roofhunter",32]);
```

(...2001)

```
publish("act3",["roofhunter",33]);
```

r: Az önce kapıyı mı kilitledi?

```
Game.clearAll();
_.INJURED = false;
Game.WORDS_HEIGHT_BOTTOM = -1;
```

(...2000)

(#act4)




# act3_jump

```
publish("start-jump-anim");
Game.FORCE_TEXT_Y = 300;
```

(...2001)

```
publish('hong-next');
sfx("bottle_toss");
```

(...833)

```
sfx("concrete_step1");
sfx("claps");
publish('hong-next');
publish("act3",["dd",4]);
publish("act3",["roofhunter",28]);
```
(...125)

`publish("act3",["roofhunter",29]);`

(...125)

`publish("act3",["roofhunter",28]);`

(...125)

`publish("act3",["roofhunter",29]);`

(...125)

```
sfx("concrete_step2");
publish('hong-next');
publish("act3",["roofhunter",28]);
```

(...125)

`publish("act3",["roofhunter",29]);`

(...125)

`publish("act3",["roofhunter",28]);`

(...125)

`publish("act3",["roofhunter",29]);`

(...125)

```
sfx("concrete_step3");
publish('hong-next');
publish("act3",["dd",5]);
publish("act3",["roofhunter",34]);
```

(...1167)

```
sfx("rustle2");
publish('hong-next');
```

(...1001)

`publish('hong-next')`

b: hayır...

(...501)

`Game.clearText();`

`publish('hong-next')`

(...1333)

```
sfx("quack");
publish('hong-next');
```

(...1333)

`publish('hong-next')`

b: hayır hayır hayır

(...501)

`Game.clearText();`

`publish('hong-next')`

(...2001)

```
sfx("rustle2");
publish('hong-next')
```

(...501)

```
sfx("concrete_step1");
publish('hong-next');
publish("act3",["dd",4]);
publish("act3",["roofhunter",30]);
```

(...167)

```
sfx("concrete_step2");
publish('hong-next');
```

(...167)

```
sfx("concrete_step3");
publish('hong-next');
publish("act3",["dd",2]);
publish("act3",["roofhunter",15]);
```

(...167)

```
sfx("bottle_slip");
publish('hong-next');
publish("act3",["dd",3]);
publish("act3",["roofhunter",16]);
```

(...833)

```
sfx("rustle");
publish('hong-next');
```

(...167)

`publish('hong-next')`

(...167)

```
publish('hong-next');
Game.FORCE_TEXT_Y = 325;
Game.OVERRIDE_FONT_SIZE = 50;
```

b: HAYIR!

(...400)

```
Game.WORDS_HEIGHT_BOTTOM = -1;
Game.FORCE_TEXT_Y = -1;
Game.clearText();
publish("act4-injury-show");
publish("hide_tabs");
```

(...2000)

```
sfx("hospital1");
publish("act4-injury", [1]);
```

(...4000)

```
stopAllSounds();
publish("act4-injury", [0]);
```

(...2000)

```
sfx("hospital2");
publish("act4-injury", [2]);
```

(...4000)

```
stopAllSounds();
publish("act4-injury", [0]);
```

(...2000)

```
sfx("hospital3");
publish("act4-injury", [3]);
```

(...8000)

```
stopAllSounds();
publish("act4-injury", [0]);
```

(...5500)

`_.INJURED = true;`

(#act4)

# Kuaz Gizlilik Politikası ve KVKK Aydınlatma Metni

_Son güncelleme: 30 Kasım 2026_

**Veri sorumlusu:** Mert Bektaş, iletişim: mertbektas.dev@gmail.com

Bu metin, Kuaz mobil uygulamasının ("Uygulama") kişisel verileri nasıl işlediğini 6698 sayılı Kişisel Verilerin Korunması Kanunu ("KVKK") kapsamında açıklar.

## 1. Hangi veriler işlenir?

Uygulama yalnızca **senin telefonunda** şu verileri işler:

- Seçtiğin uygulamaların ve İstisnalar listesine eklediğin uygulamaların paket adları (ör. `com.instagram.android`),
- Bir uygulama öne geldiğinde o uygulamanın paket adı ve zamanı, seçtiğin uygulamalarda geçirdiğin ziyaretlerin başlangıç ve bitiş zamanı (seçtiğin uygulamalar ve “Tüm uygulamaları engelle” açıkken İstisnalar listesinde olmayan uygulamalar için kayıt tutulur),
- Kullanım erişimi verdiysen: geride kalan her günün toplam ekran süresi ve o gün her uygulamada geçen süre (uygulamanın paket adıyla), son 60 gün için; İstatistik'teki geçmiş grafiği bunlarla çizilir,
- Açma denemeleri, bekleme ekranında uygulamayı açtığın zamanlar, haftalık acil durum hakkının kullanımı, odak modunun başlangıç ve bitiş zamanları, Kuaz'ın açılıp kapandığı zamanlar, ücretsiz sürümün 3 uygulama sınırına kaç kez takıldığın,
- Ayarların (saat kuralları, sınav tarihi, günlük süre, günlük açma sayısı ve açık kalma süresi), kurulumun bittiği zaman, kurulumda yazdığın adın, seçtiğin amaç (ör. "Sınava hazırlanıyorum") ve günlük ekran süren (tahminin, ör. "4-6 saat", ya da kullanım erişimi verdiysen son 7 günün ortalaması olan tek bir sayı).

Uygulama **ekran içeriğini, yazdıklarını, şifrelerini, mesajlarını, konumunu ve rehberini okumaz.** Bildirim erişimi verirsen arama bildirimleri yalnızca bellekte ve kısa süre işlenir, saklanmaz (2. bölüm). Telefon izni verirsen yalnızca bir aramanın çalıp çalmadığı ya da sürüp sürmediği okunur. Bu bilgi saklanmaz.

## 2. Erişilebilirlik izni

Kuaz, seçtiğin bir uygulama ya da “Tüm uygulamaları engelle” açıkken İstisnalar listesinde olmayan bir uygulama açıldığında bekleme ya da engel ekranını gösterebilmek için Android'in erişilebilirlik (AccessibilityService) iznini kullanır. Bu izinle Kuaz **ekrandaki pencerelerin listesini** görür. Her pencerenin türüne, yerine ve hangi uygulamaya ait olduğuna bakar. Pencerenin küçük pencere olup olmadığına da bakar. Pencerelerin içindeki yazıları ve resimleri okumaz. Bu bilgi saklanmaz. Kuaz seçtiğin bir uygulamayı bölünmüş ekranda, açılır pencerede ve küçük pencerede de görür. Sayaç da bu izinle çizilir. Engellenen uygulama açılır pencerede ya da bölünmüş ekranda kalırsa Kuaz telefonun ana ekranına döner. İzni istediğin zaman telefonunun ayarlarında Erişilebilirlik bölümünden kapatabilirsin. Kuaz açıkken bildirimlerde sessiz ve kalıcı bir "Kuaz açık" bildirimi durur; Kuaz'ın çalışıp çalışmadığını her an görmen ve engel ekranının zamanında gelmesi için gereklidir, hiçbir veri toplamaz. Kuaz yalnızca kurulu olduğu kullanıcı profilinde çalışır: ikinci kullanıcı, misafir profili, Güvenli Klasör ya da uygulama kopyaları (ör. Dual Messenger) içindeki uygulamaları göremez ve engelleyemez; güvenli modda da çalışmaz. Android 17'de Gelişmiş Koruma (Advanced Protection) açıksa Android bu izni erişilebilirlik aracı olmayan uygulamalara kapatır; o telefonlarda Kuaz çalışmaz.

**Kullanım erişimi.** Kurulum Android'in "Kullanım erişimi" izni olmadan bitmez. Kuaz gerçek ekran süreni, kilit açma sayını ve gece kilidi açmadan geçen en uzun süreyi bu izinle gösterir. En çok kullandığın uygulamalara göre öneriyi de bu izinle yapar. Telefonda bu izin sayfası açılmazsa kurulum tahminle sürer. Gece kilidi açmadan geçen en uzun süre telefonunda hesaplanır ve saklanmaz. Kuaz bu izinle, Uygulama açıkken, telefonun kullanım verisinden son 7 günün uygulama öne gelme zamanlarını ve kilitlenme/kilit açma zamanlarını okur. Kuaz açıkken erişilebilirlik hizmeti de ekran açıkken 15 saniyede bir kullanım verisinin bugünkü kısmını okur: seçtiğin uygulamalarda geçen süreyi (onların günlük süresi için). Kuaz bir pencerenin hangi uygulamaya ait olduğunu her zaman bilmez. O zaman ekrandaki uygulamayı kullanım verisinden okur. Bu bilgiler yalnızca ekrandaki sayıları, grafiği, uygulama önerilerini, günlük süre önerisini, günün puanını ve bu sınırları hesaplamak için kullanılır. Okunan kullanım verisinin kendisi (hangi uygulamanın hangi anda öne geldiği, kilit açma zamanları) **saklanmaz.** Saklanan iki şey vardır: kurulumda gördüğün günlük ortalama (yıl hesabı için tek bir sayı) ve İstatistik'teki geçmiş grafiği için geride kalan her günün toplam ekran süresi ile o gün her uygulamada geçen süre (60 gün). İkisi de telefonunda durur ve yalnızca kendi Google yedeğine girer (bkz. 4. bölümdeki yedekleme); Kuaz'a gönderilmez. İzni telefonunun ayarlarındaki Kullanım erişimi sayfasından istediğin zaman kapatırsın. Engelleme sürer. Bu sayılar ve öneriler görünmez.

**Bildirim erişimi (isteğe bağlı).** Bu izni verirsen Kuaz, engellediğin bir uygulamadan arama geldiğini anlar ve arama sürerken o uygulamanın üstüne bekleme ya da engel ekranı getirmez. Bunun için gelen her bildirimde yalnızca bildirimin arama olup olmadığına ve hangi uygulamadan geldiğine bakar; bildirimlerin başlığını, metnini, kişi adlarını ya da numaraları okumaz. Bir arama bildirimi geldiğinde yalnızca o uygulamanın paket adını (ör. `com.instagram.android`) ve bildirimin sistemdeki kimliğinden türetilmiş bir sayıyı, arama sürdükçe ve bittikten sonra yaklaşık 1,5 saniye, yalnızca telefonun belleğinde tutar. Bunlar hiçbir yere kaydedilmez, yedeğe girmez ve telefondan gönderilmez. İzin kurulumda istenmez; Kuaz'ın Ayarlar sayfasındaki "Bildirim erişimi" satırından açılır. İzni istediğin zaman telefonunun ayarlarındaki bildirim erişimi sayfasından kapatabilirsin; o zaman Kuaz yalnızca telefonun kendi aramalarını tanır ve engellediğin bir uygulamadan gelen aramanın üstüne bekleme ekranı gelebilir.

**Telefon izni (isteğe bağlı).** Kuaz'ın Ayarlar sayfasındaki "Telefon" satırından açılır. Kuaz bu izinle bir aramanın çaldığını ya da sürdüğünü Android'den öğrenir. Telefonun kendi aramasının üstüne bekleme ya da engel ekranı getirmez. Numarayı, kimin aradığını ve arama kaydını okumaz. Bu bilgi saklanmaz, yedeğe girmez ve telefondan gönderilmez. İzni telefonunun ayarlarından istediğin zaman kapatırsın. O zaman Kuaz aramayı telefonun ses durumundan anlar.

## 3. Verilerin işlenme amacı ve hukuki sebebi

Veriler yalnızca Uygulama'nın temel işlevini sunmak için (bekleme ve engel ekranı, sayaç, İstatistik, odak serisi) işlenir. Hukuki sebep: KVKK m. 5/2-c (sözleşmenin ifası).

## 4. Aktarım

Sen kendin paylaşmadıkça veriler **Kuaz'a gönderilmez** ve üçüncü kişilerle paylaşılmaz. Kuaz'ın sunucusu yoktur; reklam ve analitik aracı kullanılmaz.

**Google yedeği.** Telefonunda Google yedeklemesi açıksa Android, ayarlarını (seçtiğin uygulamalar, saat kuralları, sınav tarihi, günlük süre, günlük açma sayısı, açık kalma süresi, adın, amacın, ekran süresi sayın) ve 60 günlük kayıtlarını (açma denemeleri, engeller, açılışlar, ziyaret süreleri, odak modu kayıtları, kullanım erişimi verdiysen her günün uygulama süreleri) **kendi Google hesabına** yedekler; yeni telefonda ya da Uygulamayı yeniden kurduğunda bunlar geri gelir. Yedek yalnızca telefonunda ekran kilidi varsa yapılır ve ekran kilidinle uçtan uca şifrelenir; Kuaz bu yedeğe erişemez. Yeni telefona kabloyla ya da Wi-Fi ile doğrudan aktarımda da aynı veriler taşınır. Yedek, Google'ın sunucularında (yurt dışında olabilir) senin hesabında durur. Ekran içeriği, kullanım erişimiyle okunan kullanım verisinin kendisi (hangi uygulamanın hangi anda öne geldiği) ve o anki ziyaret bilgisi yedeğe girmez. Yedeklemeyi telefonunun yedekleme ayarlarından kapatabilirsin.

**Kuaz kaydını paylaşma.** Ayarlar'daki "Kuaz kaydını paylaş"a dokunursan Kuaz; kaydın son bölümünü (hangi uygulama, ne zaman, ne kadar süre; en çok 500 satır) ve özet sayılarını, telefon modelini, Android ve Kuaz sürümünü, saat dilimini ve ayarlarının özetini metin olarak hazırlar. Adın ve amacın bu metne girmez. Metni sen seçtiğin uygulamayla gönderirsin; Kuaz kendiliğinden hiçbir şey göndermez. Bize gönderirsen metni yalnızca bildirdiğin sorunu incelemek için kullanır, iş bitince sileriz.

## 5. Saklama süresi

Engelleme ve ziyaret kayıtları ile günlük uygulama süreleri telefonunda 60 gün saklanır ve sonra otomatik silinir. Odak modu kayıtları, odak serisi hesaplanabilsin diye Uygulama kaldırılana kadar saklanır. Uygulamayı kaldırdığında tüm veriler telefonundan silinir. Google yedeğindeki kopya, yedeklemeyi kapatıp yedeği sildiğinde silinir.

## 6. Hakların (KVKK m. 11)

Kişisel verilerinin işlenip işlenmediğini öğrenme, bilgi talep etme, düzeltme, silme ve itiraz etme haklarına sahipsin. Veriler yalnızca telefonunda ve kendi Google yedeğinde tutulduğu için silme hakkını Uygulamayı kaldırarak ya da telefon ayarlarından uygulama verilerini temizleyerek, yedekteki kopya için de telefonunun yedekleme ayarlarından doğrudan kullanabilirsin. Diğer talepler için: mertbektas.dev@gmail.com

## 7. Çocuklar

Uygulama 13 yaş altındaki çocuklara yönelik değildir.

## 8. Değişiklikler

Bu metin güncellenirse yeni sürümü bu sayfada yayımlanır.

---

# Kuaz Privacy Policy

_Last updated: 30 November 2026_

**Data controller:** Mert Bektaş, contact: mertbektas.dev@gmail.com

This text explains how the Kuaz mobile app ("the App") processes personal data under Turkish Personal Data Protection Law no. 6698 ("KVKK"). The Turkish text above is the original. If the two differ, the Turkish text applies.

## 1. What data is processed?

The App processes the following data **only on your phone**:

- The package names of the apps you pick and of the apps on your Exceptions list (for example `com.instagram.android`),
- When an app comes to the front, its package name and the time, and the start and end times of your visits to the apps you pick (a log is kept for the apps you pick and, while “Block all apps” is on, for apps that are not on your Exceptions list),
- If you gave usage access: each past day's total screen time and the time spent in each app that day (by the app's package name), for the last 60 days. The history chart in Stats is drawn from these,
- Open attempts, the times you opened an app on the wait screen, the use of your weekly emergency pass, focus mode start and end times, the times Kuaz was turned on and off, and how many times you reached the free version's 3-app limit,
- Your settings (time rules, exam date, daily time, daily opens and time per open), the time setup finished, the name you typed in setup, the goal you picked and your daily screen time (your guess, or with usage access one number, the average of the last 7 days).

The App **does not read your screen content, what you type, your passwords, your messages, your location or your contacts.** If you give notification access, call notifications are processed only in memory and for a short time, and are not kept (section 2). If you give the phone permission, only whether a call is ringing or on is read. It isn't kept.

## 2. Accessibility permission

Kuaz uses Android's accessibility (AccessibilityService) permission to show the wait screen or the block screen when you open an app you picked or, while “Block all apps” is on, an app that is not on your Exceptions list. With this permission Kuaz sees **the list of windows on your screen**. It looks at each window's type, place and the app it belongs to. It also looks at whether a window is a small picture-in-picture window. It doesn't read the text or images inside windows. None of this is kept. Kuaz also sees an app you picked in split screen, a pop-up or a small window. The timer is drawn with this permission too. If a blocked app stays in a pop-up or split screen, Kuaz goes to your phone's home screen. You can turn the permission off at any time under Accessibility in your phone settings. While Kuaz is on, a quiet, permanent "Kuaz is on" notification stays in your notifications. It lets you see at any moment whether Kuaz is running and makes the block screen come on time. It collects no data. Kuaz works only in the user profile it is installed in. It cannot see or block apps in a second user, a guest profile, Secure Folder or app copies (for example Dual Messenger). It does not work in safe mode. On Android 17, if Advanced Protection is on, Android closes this permission to apps that are not accessibility tools. Kuaz does not work on those phones.

**Usage access.** Setup doesn't finish without Android's "Usage access" permission. With it, Kuaz shows your real screen time, your unlocks and your longest time at night without an unlock. It also suggests apps from the ones you use most. If your phone can't open that settings page, setup goes on with your guess. The longest time at night without an unlock is worked out on your phone and isn't kept. With this permission, while the App is open, Kuaz reads from your phone's usage data the times apps came to the front and the lock and unlock times for the last 7 days. While Kuaz is on, the accessibility service also reads today's part of the usage data every 15 seconds while the screen is on: the time spent in the apps you picked (for their daily time). Kuaz doesn't always know which app a window belongs to. Then it reads the app on screen from your usage data. This information is used only to work out the numbers on screen, the chart, the app suggestions, the daily time suggestion, today's score and these limits. The usage data that is read (which app came to the front at which moment, unlock times) **is not kept.** Two things are kept: the daily average you see in setup (one number, for the yearly figure) and, for the history chart in Stats, each past day's total screen time and the time spent in each app that day (60 days). Both stay on your phone and go only into your own Google backup (see backup in section 4). They are not sent to Kuaz. Turn usage access off at any time on its page in your phone settings. Blocking goes on. These numbers and suggestions don't show.

**Notification access (optional).** If you give this permission, Kuaz can tell that a call is coming from an app you block, and puts no wait or block screen over that app during the call. For this it looks only at whether each incoming notification is a call and which app it came from. It does not read the title, the text, contact names or numbers of notifications. When a call notification arrives, it keeps only that app's package name (for example `com.instagram.android`) and a number derived from the notification's system ID, during the call and for about 1.5 seconds after it, in your phone's memory only. These are not saved anywhere, do not go into the backup and are not sent from your phone. The permission is not asked for in setup. Turn it on from the "Notification access" row in Kuaz's Settings. Turn it off at any time on the notification access page in your phone settings. Kuaz then knows only the phone's own calls, and a wait screen can come over a call from an app you block.

**Phone permission (optional).** Turn it on from the "Phone" row in Kuaz's Settings. With it, Kuaz learns from Android that a call is ringing or on. No wait or block screen goes over the phone's own call. Kuaz doesn't read the number, who is calling or your call log. None of this is kept, backed up or sent from your phone. Turn the permission off in phone settings at any time. Kuaz then tells a call by the phone's audio state.

## 3. Purpose and legal basis

Data is processed only to provide the App's core function (the wait and block screens, the timer, Stats, the focus streak). Legal basis: KVKK art. 5/2-c (performance of a contract).

## 4. Transfers

Unless you share it yourself, your data **is not sent to Kuaz** and is not shared with third parties. Kuaz has no server and uses no ads or analytics.

**Google backup.** If Google backup is on on your phone, Android backs up your settings (the apps you picked, time rules, exam date, daily time, daily opens, time per open, your name, your goal, your screen time number) and your 60-day logs (open attempts, blocks, opens, visit times, focus mode logs and, with usage access, each day's app times) **to your own Google account**. They come back on a new phone or when you install the App again. The backup is made only if your phone has a screen lock, and it is end-to-end encrypted with your screen lock. Kuaz cannot reach this backup. The same data moves in a direct transfer to a new phone by cable or Wi-Fi. The backup sits in your account on Google's servers, which may be outside Turkey. Screen content, the usage data read with usage access (which app came to the front at which moment) and the visit in progress do not go into the backup. You can turn backup off in your phone's backup settings.

**Sharing the Kuaz log.** If you tap "Share Kuaz log" in Settings, Kuaz prepares as text the latest part of the log (which app, when, for how long, 500 lines at most), its summary numbers, your phone model, the Android and Kuaz versions, your time zone and a summary of your settings. Your name and goal are not in this text. You send the text with an app you choose. Kuaz sends nothing on its own. If you send it to us, we use it only to look into the problem you reported and delete it when that is done.

## 5. Retention

Block and visit logs and daily app times are kept on your phone for 60 days and then deleted automatically. Focus mode logs are kept until the App is removed, so the focus streak can be counted. When you remove the App, all data is deleted from your phone. The copy in your Google backup is deleted when you turn backup off and delete the backup.

## 6. Your rights (KVKK art. 11)

You have the right to learn whether your personal data is processed, to ask for information, and to have it corrected, deleted or to object. Because the data is kept only on your phone and in your own Google backup, you can use your right to deletion directly: remove the App or clear its data in phone settings, and delete the backup copy in your phone's backup settings. For other requests: mertbektas.dev@gmail.com

## 7. Children

The App is not directed at children under 13.

## 8. Changes

If this text is updated, the new version is published on this page.

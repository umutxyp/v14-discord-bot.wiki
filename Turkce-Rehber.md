# Türkçe Rehber

![v14-discord-bot: tek dosyada hem /slash hem !prefix komutu](images/banner.png)

Bu sayfa, **v14-discord-bot** şablonunu Türkçe olarak kısaca anlatır. Daha fazla ayrıntı için bölüm sonlarındaki bağlantılardan İngilizce sayfalara geçebilirsiniz.

## Bu proje nedir?

**v14-discord-bot**, **discord.js v14.27** ile yazılmış, üretime hazır bir Discord bot şablonudur. **Umut Bayraktar** tarafından [Codeshare](https://codeshare.me) bünyesinde geliştirilmiştir.

Öne çıkan özellikleri:

- **Bir komut, iki kullanım:** Her komut tek bir dosyadır ve hem `/komut` (slash) hem de `!komut` (prefix) olarak çalışır. Kodu iki kez yazmazsınız.
- **Türüne göre okunan prefix argümanları:** Prefix argümanları, komutun slash seçeneklerine göre çözümlenir. Kullanıcı, rol, kanal, sayı, evet/hayır, sabit seçimler (choices), alt komutlar ve `"tırnaklı metin"` desteklenir.
- **Components V2 arayüzü:** Embed yerine container, section, küçük resim, medya galerisi, buton ve seçim menüleri kullanılır.
- **Hazır sharding:** `npm start` bir `ShardingManager` başlatır (`TOTAL_SHARDS=auto`). `/stats` tüm shard'lardan veri toplar.
- **Güvenli başlangıç:** Token ve Message Content intent'i, shard'lar başlamadan önce kontrol edilir; ayar hatalıysa bot durmadan çöküp yeniden başlamaz, sorunu yazıp kapanır.
- **Eksiksiz komut sistemi:** Kategoriler (klasör adları), takma adlar (alias), kullanıcı başına bekleme süresi (cooldown), kullanıcı ve bot yetki kontrolleri, yalnızca bot sahiplerine özel komutlar ve otomatik tamamlama.
- **Tek bağımlılık:** Çalışmak için yalnızca `discord.js` gerekir. `.env` dosyasını Node.js'in kendisi okur, `dotenv` paketine gerek yoktur.

## Gereksinimler

| Gereken | Sürüm / not |
| --- | --- |
| Node.js | **20.12 veya üstü** (22 LTS önerilir) |
| npm | Node.js ile birlikte gelir |
| Discord hesabı | Bot uygulaması oluşturmak için |

`node -v` komutuyla sürümünüzü kontrol edin. 20.12'den eski bir sürümde bot `TypeError: process.loadEnvFile is not a function` hatası verir.

## Kurulum

1. [Discord Developer Portal](https://discord.com/developers/applications) üzerinden **New Application** ile bir uygulama oluşturun.
2. **Bot** sekmesinde **Reset Token**'a basın ve token'ı kopyalayın. Token botunuzun şifresidir; kimseyle paylaşmayın.
3. Prefix komutlarını (`!ping` gibi) kullanacaksanız aynı sekmede **Privileged Gateway Intents** altındaki **Message Content Intent**'i açın ve kaydedin. Sadece slash komutları istiyorsanız bu adımı atlayıp `.env` dosyasında `PREFIX_ENABLED=false` yapın.
4. Botu sunucunuza **`bot`** ve **`applications.commands`** kapsamlarıyla davet edin (**OAuth2** → **URL Generator**). Bot yetkileri olarak **View Channels**, **Send Messages**, **Send Messages in Threads** ve **Read Message History** yeterlidir.
5. Kodu indirip kurun:

   ```bash
   git clone https://github.com/umutxyp/v14-discord-bot.git
   cd v14-discord-bot
   npm install
   ```

6. Ayar dosyasını oluşturun:

   | Sistem | Komut |
   | --- | --- |
   | macOS / Linux | `cp .env.example .env` |
   | Windows (PowerShell) | `Copy-Item .env.example .env` |
   | Windows (Komut İstemi) | `copy .env.example .env` |

7. `.env` dosyasını açın ve token'ı yapıştırın:

   ```dotenv
   DISCORD_TOKEN=tokeniniz-buraya
   ```

8. Botu başlatın:

   ```bash
   npm start
   ```

Sunucunuzda `/help` veya `!help` yazarak deneyin. Botu sadece etiketlerseniz (`@BotAdı`) size prefix'ini söyler.

Ayrıntılı anlatım: [Installation](Installation)

## Çalıştırma komutları

| Komut | Ne yapar |
| --- | --- |
| `npm start` | Üretim modu. Token ve intent'i kontrol eder, slash komutlarını senkronize eder (`DEPLOY_ON_START=true` ise), `PORT` doluysa sağlık kontrolünü açar ve shard'ları başlatır. |
| `npm run dev` | Komutları senkronize eder ve sharding olmadan tek süreç çalıştırır. Geliştirme ve küçük botlar için. |
| `npm run deploy` | Sadece slash komutlarını Discord'a kaydeder. |
| `npm run lint` / `npm run format` | ESLint / Prettier. |

## Ayarlar (`.env`)

| Değişken | Varsayılan | Açıklama |
| --- | --- | --- |
| `DISCORD_TOKEN` | (yok) | **Zorunlu.** Bot token'ı. |
| `PREFIX_ENABLED` | `true` | `false` yaparsanız bot sadece slash komutlarıyla çalışır ve Message Content intent'ine gerek kalmaz. |
| `PREFIX` | `!` | Mesaj komutlarının ön eki. |
| `OWNER_IDS` | (boş) | Virgülle ayrılmış kullanıcı ID'leri. Sahipler cooldown'a takılmaz ve `ownerOnly` komutları kullanabilir. |
| `DEV_GUILD_ID` | (boş) | Doluysa slash komutları sadece bu sunucuya kaydedilir ve değişiklikler anında görünür. Üretimde boş bırakın. |
| `DEPLOY_ON_START` | `true` | `npm start` her çalıştığında slash komutlarını senkronize eder. `npm run dev` bu ayardan bağımsız olarak her zaman senkronize eder. |
| `TOTAL_SHARDS` | `auto` | `auto` (küçük harfle) Discord'un önerdiği sayıyı kullanır; isterseniz 1 veya daha büyük sabit bir tam sayı da yazabilirsiniz. |
| `BOT_STATUS` | `Umut Bayraktar ♥ /help` | Botun özel durum yazısı. |
| `ACCENT_COLOR` | `#5865F2` | Components V2 kartlarının vurgu rengi (hex, `#` isteğe bağlı). |
| `PORT` | (boş) | Doluysa bu portta JSON sağlık kontrolü (health check) sunar. Hosting platformları ve uptime izleyicileri için. |

> **Not:** `PREFIX_ENABLED` ve `DEPLOY_ON_START` için `1`, `true`, `yes`, `on` değerleri "açık" sayılır; başka her değer "kapalı" demektir. Yani `evet` yazarsanız ayar kapanır. Boş bırakırsanız varsayılan kullanılır.

Ayrıntılı anlatım: [Configuration](Configuration)

## Hazır komutlar

| Slash | Prefix (varsayılan `!`) | Ne yapar |
| --- | --- | --- |
| `/help [command]` | `!help`, `!h`, `!commands`, `!yardim` | Kategori menülü yardım ya da tek bir komutun ayrıntıları. |
| `/ping` | `!ping`, `!latency`, `!gecikme` | WebSocket ve API gecikmesi, shard bilgisi, **Refresh** butonu. |
| `/avatar [user]` | `!avatar`, `!av`, `!pp`, `!pfp` | Genel ve sunucu avatarı; PNG / JPG / WEBP (ve GIF) bağlantıları. |
| `/banner [user]` | `!banner`, `!bnr`, `!afis` | Profil ve sunucu banner'ı ya da profil vurgu rengi. |
| `/stats` | `!stats`, `!botinfo`, `!info`, `!istatistik` | Sunucu, üye, bellek bilgisi ve tüm shard'ların dökümü. |

Bilmekte fayda var:

- Komutlar **yalnızca sunucularda** çalışır, özel mesajda (DM) çalışmaz.
- Prefix komutlarındaki evet/hayır seçeneklerine `evet` ve `hayır` (ya da `hayir`) da yazılabilir.
- Botu etiketlemek de prefix gibi çalışır: `@BotAdı ping`.

Ayrıntılı anlatım: [Commands](Commands)

## Kendi komutunuzu yazmak

`src/commands/<kategori>/` içine yeni bir dosya ekleyin. Otomatik yüklenir, hem slash hem prefix olarak çalışır ve `/help` içinde klasör adıyla görünür:

```js
'use strict';

const { InteractionContextType, SlashCommandBuilder } = require('discord.js');
const ui = require('../../utils/ui');

/** @type {import('../../utils/loader').Command} */
module.exports = {
  data: new SlashCommandBuilder()
    .setName('merhaba')
    .setDescription('Selam verir.')
    .setContexts(InteractionContextType.Guild),
  aliases: ['selam'], // !merhaba ve !selam
  cooldown: 5, // kullanıcı başına saniye

  async execute(ctx) {
    const container = ui.container().addTextDisplayComponents((t) => t.setContent(`### 👋 Merhaba, ${ctx.user.username}!`));
    return ctx.reply(ui.payload([container]));
  },
};
```

- `ctx.options` slash ve prefix için aynı şekilde çalışır (`getString`, `getUser`, `getRole`...).
- Hatalı kullanımda `throw new UsageError('mesaj')` yazın; kullanıcı mesajınızı ve doğru kullanımı görür.
- Butonlar ve menüler için `komut:işlem:parametre` biçiminde bir custom ID verin ve aynı dosyada `handleComponent(interaction, params)` fonksiyonunu export edin.
- Komutu ekledikten sonra botu yeniden başlatın. `DEPLOY_ON_START=true` (varsayılan) iken ya da `npm run dev` ile slash komutları otomatik senkronize edilir; aksi halde ayrıca `npm run deploy` çalıştırın.

Ayrıntılı anlatım: [Writing Commands](Writing-Commands)

## Yayına alma

- Üretimde **`npm start`** kullanın; `DEV_GUILD_ID` boş olsun.
- Sunucuda geliştirme araçlarına ihtiyaç yoksa kurulumu `npm ci --omit=dev` ile yapabilirsiniz.
- Render, Railway veya Replit gibi platformlarda ayarları platformun ortam değişkenlerine girin, başlatma komutu olarak `npm start` yazın ve sağlık kontrolü için `PORT` kullanın.
- Ölen shard'lar otomatik yeniden başlatılır. Bot `SIGINT` / `SIGTERM` aldığında tüm shard'ları düzgünce kapatır.

Ayrıntılı anlatım: [Deployment](Deployment)

## Sık karşılaşılan sorunlar

| Hata / durum | Çözüm |
| --- | --- |
| `DISCORD_TOKEN is missing...` | `.env` dosyası proje klasöründe (package.json'ın yanında) olmalı ve `DISCORD_TOKEN=` satırı dolu olmalı. |
| `The bot token is invalid...` | Developer Portal'da **Reset Token** yapın ve yeni token'ı yapıştırın. |
| `Prefix commands need the "Message Content Intent"...` | Intent'i açın ya da `PREFIX_ENABLED=false` yapın. |
| Slash komutları görünmüyor | Botun `applications.commands` ile davet edildiğinden ve komutların senkronize edildiğinden emin olun; Discord'u **Ctrl + R** (macOS'ta **Cmd + R**) ile yenileyin. `DEV_GUILD_ID` doluysa komutlar sadece o sunucuda görünür. |
| Komutlar iki kez görünüyor | Hem test sunucusuna hem global kaydettiniz; ayrıntılar [Troubleshooting](Troubleshooting#every-slash-command-shows-up-twice) sayfasında. |
| Prefix komutları (`!ping` gibi) cevap vermiyor | `PREFIX_ENABLED` ve `PREFIX` ayarlarını, botun o kanalda mesaj görme ve gönderme yetkisini kontrol edin. Botu yalnızca etiketlerseniz prefix'ini söyler. |
| Windows'ta `'cp' is not recognized` | Komut İstemi'nde `copy .env.example .env`, PowerShell'de `Copy-Item .env.example .env` kullanın. |

Ayrıntılı anlatım: [Troubleshooting](Troubleshooting)

## Emeği geçenler

v14-discord-bot, **[Umut Bayraktar](https://github.com/umutxyp)** tarafından **[Codeshare](https://codeshare.me)** bünyesinde geliştirilmiştir ve **MIT Lisansı** ile yayınlanmıştır. İşinize yaradıysa [depoya](https://github.com/umutxyp/v14-discord-bot) yıldız vermeyi unutmayın.

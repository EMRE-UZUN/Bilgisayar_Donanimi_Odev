#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <UniversalTelegramBot.h>

/* 🔹 WiFi */
const char* ssid = "Emre";
const char* password = "135792468";

/* 🔹 Telegram */
#define BOT_TOKEN "8098542024:AAFt-Y92ACyeTMlNFiPlZzwS4oEe9fhkCgc"
#define CHAT_ID "6926866996"

WiFiClientSecure secured_client;
UniversalTelegramBot bot(BOT_TOKEN, secured_client);

/* 🔹 Donanım */
int buzzerPin = D3;   // Deneyap Kart G → GPIO4
int mq2Pin = A0;

/* 🔹 Gaz Ölçüm */
int olcumler[5];
int olcumIndex = 0;
int ortalamaGaz = 0;

/* 🔹 Kalibrasyon */
int ortamDegeri = 0;
int esikDegeri = 0;
int esikUst = 0;
int esikAlt = 0;

/* 🔹 Durum */
bool buzzerSusturuldu = false;
bool suAnTehlikeli = false;
String oncekiSeviye = "";

/* 🔹 Telegram */
unsigned long sonTelegramKontrol = 0;

void setup() {
  Serial.begin(115200);
  pinMode(buzzerPin, OUTPUT);

  for (int i = 0; i < 5; i++) olcumler[i] = 0;

  /* 🌐 WiFi */
  WiFi.begin(ssid, password);
  secured_client.setInsecure();
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  bot.sendMessage(CHAT_ID, "⏳ MQ-2 isiniyor (1 dk)...", "");

  /* 🔥 MQ-2 ISINMA (TEST İÇİN 1 DK) */
  delay(60000);   // GERÇEK KULLANIM: 900000 (15 dk)

  /* 🧪 ORTAM KALİBRASYONU */
  long toplam = 0;
  for (int i = 0; i < 50; i++) {
    toplam += analogRead(mq2Pin);
    delay(50);
  }
  ortamDegeri = toplam / 50;

  esikDegeri = ortamDegeri + 300;
  esikUst = esikDegeri;
  esikAlt = esikDegeri - 150;

  bot.sendMessage(
    CHAT_ID,
    "✅ MQ-2 hazir\nOrtam: " + String(ortamDegeri) +
    "\nEsik: " + String(esikDegeri),
    ""
  );
}

void loop() {

  /* 📩 TELEGRAM KOMUTLARI */
  if (millis() - sonTelegramKontrol > 2000) {
    int yeniMesaj = bot.getUpdates(bot.last_message_received + 1);
    while (yeniMesaj) {
      for (int i = 0; i < yeniMesaj; i++) {
        String msg = bot.messages[i].text;
        if (bot.messages[i].chat_id == CHAT_ID) {

          if (msg == "/sustur") {
            buzzerSusturuldu = true;
            digitalWrite(buzzerPin, LOW);
            bot.sendMessage(CHAT_ID, "🔕 Buzzer susturuldu", "");
          }
          else if (msg == "/ac") {
            buzzerSusturuldu = false;
            bot.sendMessage(CHAT_ID, "🔔 Buzzer aktif", "");
          }
          else if (msg == "/durum") {
            bot.sendMessage(
              CHAT_ID,
              "📊 DURUM\nGaz: " + String(ortalamaGaz) +
              "\nSeviye: " + oncekiSeviye +
              "\nBuzzer: " + (buzzerSusturuldu ? "Kapali" : "Acik"),
              ""
            );
          }
        }
      }
      yeniMesaj = bot.getUpdates(bot.last_message_received + 1);
    }
    sonTelegramKontrol = millis();
  }

  /* 🌫️ GAZ OKUMA + ORTALAMA */
  int anlik = analogRead(mq2Pin);
  olcumler[olcumIndex] = anlik;
  olcumIndex = (olcumIndex + 1) % 5;

  int toplam = 0;
  for (int i = 0; i < 5; i++) toplam += olcumler[i];
  ortalamaGaz = toplam / 5;

  Serial.println(ortalamaGaz);

  /* 🔒 HİSTEREZİS */
  if (!suAnTehlikeli && ortalamaGaz > esikUst) {
    suAnTehlikeli = true;
  }
  if (suAnTehlikeli && ortalamaGaz < esikAlt) {
    suAnTehlikeli = false;
  }

  /* 🚦 SEVİYE */
  String seviye;
  int bip = 0;

  if (!suAnTehlikeli) {
    seviye = "✅ Guvenli";
  }
  else if (ortalamaGaz < esikDegeri + 300) {
    seviye = "⚠️ Dusuk Tehlike";
    bip = 400;
  }
  else if (ortalamaGaz < esikDegeri + 700) {
    seviye = "🚨 Orta Tehlike";
    bip = 200;
  }
  else {
    seviye = "🔥 Cok Tehlikeli";
    bip = 80;
  }

  /* 📩 DURUM / SEVİYE DEĞİŞTİ */
  if (seviye != oncekiSeviye) {

    if (suAnTehlikeli) {
      bot.sendMessage(
        CHAT_ID,
        "🚨 DURUM DEGISTI\nSeviye: " + seviye +
        "\nDeger: " + String(ortalamaGaz),
        ""
      );
    } else {
      bot.sendMessage(CHAT_ID, "✅ Tehlike gecti. Ortam guvenli.", "");
    }

    oncekiSeviye = seviye;
  }

  /* 🔊 BUZZER */
  if (suAnTehlikeli && !buzzerSusturuldu) {
    digitalWrite(buzzerPin, HIGH);
    delay(bip);
    digitalWrite(buzzerPin, LOW);
    delay(bip);
  } else {
    digitalWrite(buzzerPin, LOW);
  }

  delay(100);
}

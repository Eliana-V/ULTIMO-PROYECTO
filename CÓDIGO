#define BLYNK_TEMPLATE_ID   "TMPL2PFSi82nA"
#define BLYNK_TEMPLATE_NAME "Sensor temperatura y humedad"
#define BLYNK_AUTH_TOKEN    "XID1gJZjxOp6c91Jn9bU5_3IIaabaOfB"
const char* telegramBotToken = "9014922651:AAFefjklxTzlXPvpvgrz-SFKmnHtYv_tuVo";
const char* telegramChatId = "5832161229";
#define BLYNK_PRINT Serial

#include <BlynkSimpleEsp32.h>
#include "WiFi.h"
#include "ESPAsyncWebServer.h"
#include <Adafruit_Sensor.h>
#include <DHT.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
#include <math.h>
#include <UniversalTelegramBot.h>
#include <ArduinoJson.h>

const char* ssid = "PB-UNILIBRE";
const char* password = "";

#define DHTPIN 14
#define DHTTYPE DHT11

WiFiClientSecure client;
UniversalTelegramBot bot(telegramBotToken, client);

DHT dht(DHTPIN, DHTTYPE);
BlynkTimer timer;

const float TEMP_CHANGE_THRESHOLD = 0.5;  // °C de cambio para generar una alarma
const float HUM_CHANGE_THRESHOLD = 2.0;   // % de cambio para generar una alarma
float currentTemperature = NAN;
float currentHumidity = NAN;
const unsigned long SENSOR_CHECK_INTERVAL = 10000;
unsigned long lastSensorCheck = 0;
float lastAlertTemperature = NAN;
float lastAlertHumidity = NAN;

AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML><html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" integrity="sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">
  <style>
    html {
     font-family: Arial;
     display: inline-block;
     margin: 0px auto;
     text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels{
      font-size: 1.5rem;
      vertical-align:middle;
      padding-bottom: 15px;
    }
</style>
</head>
<body>
  <h2>ESP32: Temperatura y humedad</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i> 
    <span class="dht-labels">Temperature</span> 
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i> 
    <span class="dht-labels">Humidity</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function ( ) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 10000 ) ;

setInterval(function ( ) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 10000 ) ;
</script>
</html>)rawliteral";

void enviarTemperatura(){
    float h = dht.readHumidity();
    float t = dht.readTemperature();
    float f = dht.readTemperature(true);

    Serial.println(h);
    Serial.println("\n");
    Serial.println(t);
    Serial.println("\n");
    Serial.println(f);
    Serial.println("\n");
    Blynk.virtualWrite(V0, t);
    Blynk.virtualWrite(V1, h);
    Blynk.virtualWrite(V2, f);

    if(t>=30){
      bot.sendMessage(telegramChatId, "Temp alta");
    }else if(t <30 && t>=20){
      bot.sendMessage(telegramChatId, "Temp media");
    }else{
      bot.sendMessage(telegramChatId, "Temp Baja");
    }
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);

  dht.begin();
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, password);
  client.setCACert(TELEGRAM_CERTIFICATE_ROOT);
  
  // Inicia Wi-Fi con tiempo límite y configura Blynk.
  WiFi.mode(WIFI_STA);

  WiFi.begin(ssid, password);
  unsigned long wifiStart = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - wifiStart < 20000) {
    delay(500);
    Serial.println("Conectando a WiFi...");
  }
  if (WiFi.status() == WL_CONNECTED) {
    Serial.print("IP local: ");
    Serial.println(WiFi.localIP());
    Blynk.connect(3000);
  } else {
    Serial.println("WiFi no conectado; el dispositivo seguirá intentando.");
  }

  timer.setInterval(2000L, enviarTemperatura);

  server.begin();
}
 
void loop(){
  delay(2000);
  if (WiFi.status() == WL_CONNECTED) {
    Blynk.run();
    timer.run();
  }
}

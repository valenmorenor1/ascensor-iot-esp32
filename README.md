#include <WiFi.h>
#include <HTTPClient.h>
#include <Stepper.h>

// -------- CONFIGURACIÓN WIFI --------
const char* ssid = "TU_WIFI";
const char* password = "TU_PASSWORD";

// -------- THINGSPEAK --------
String apiKey = "TU_API_KEY";  // Pega aquí tu Write API Key
const char* server = "http://api.thingspeak.com/update";

// -------- MOTOR --------
const int stepsPerRevolution = 2048;
Stepper motor(stepsPerRevolution, 19, 5, 18, 17);

// -------- JOYSTICK --------
int joyY = 35;

// -------- FINALES DE CARRERA --------
int finArriba = 23;
int finAbajo = 22;

// -------- LEDS --------
int ledSube = 27;
int ledBaja = 14;

// -------- VARIABLES --------
int valorJoy;

void setup() {

  Serial.begin(115200);

  pinMode(finArriba, INPUT_PULLUP);
  pinMode(finAbajo, INPUT_PULLUP);

  pinMode(ledSube, OUTPUT);
  pinMode(ledBaja, OUTPUT);

  motor.setSpeed(10);

  // -------- CONEXIÓN WIFI --------
  WiFi.begin(ssid, password);
  Serial.print("Conectando a WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi conectado");
}

void loop() {

  valorJoy = analogRead(joyY);

  bool arriba = digitalRead(finArriba);
  bool abajo = digitalRead(finAbajo);

  int estado = 0; 
  // 1 = sube, -1 = baja, 0 = detenido

  // SUBIR
  if (valorJoy > 3000 && arriba == HIGH) {

    digitalWrite(ledSube, HIGH);
    digitalWrite(ledBaja, LOW);

    motor.step(10);
    estado = 1;
  }

  // BAJAR
  else if (valorJoy < 1000 && abajo == HIGH) {

    digitalWrite(ledBaja, HIGH);
    digitalWrite(ledSube, LOW);

    motor.step(-10);
    estado = -1;
  }

  // DETENIDO
  else {

    digitalWrite(ledSube, LOW);
    digitalWrite(ledBaja, LOW);
    estado = 0;
  }

  // FINAL ARRIBA
  if (arriba == LOW) {
    parpadear(ledSube);
  }

  // FINAL ABAJO
  if (abajo == LOW) {
    parpadear(ledBaja);
  }

  // -------- ENVÍO A THINGSPEAK --------
  if (WiFi.status() == WL_CONNECTED) {

    HTTPClient http;

    String url = server;
    url += "?api_key=" + apiKey;
    url += "&field1=" + String(valorJoy);
    url += "&field2=" + String(arriba);
    url += "&field3=" + String(abajo);
    url += "&field4=" + String(estado);

    http.begin(url);
    int httpCode = http.GET();

    Serial.print("Enviado a ThingSpeak, código: ");
    Serial.println(httpCode);

    http.end();
  }

  delay(15000); // ThingSpeak permite envío cada 15s
}

// -------- PARPADEO --------
void parpadear(int led) {
  digitalWrite(led, HIGH);
  delay(250);
  digitalWrite(led, LOW);
  delay(250);
}

# color-sens-convyor
#include <Servo.h>

// ================= SERVOS =================
Servo blueServo;
Servo greenServo;
Servo redServo;

const int STOP  = 90;
const int LEFT  = 60;
const int RIGHT = 120;

const int SERVO_TIME = 300;

// ================= MOTOR DRIVER =================
#define INA 2
#define INB 4
#define ENA 3

void motorForward() {
  digitalWrite(INA, LOW);
  digitalWrite(INB, HIGH);
  analogWrite(ENA, 200);
}

void motorStop() {
  digitalWrite(INA, LOW);
  digitalWrite(INB, HIGH);
  analogWrite(ENA, 0);
}

// ================= IR SENSORS =================
#define IR_COLOR A1
#define IR_BLUE  A2
#define IR_GREEN A3
#define IR_RED   A4

// ================= COLOR SENSOR =================
#define S0 9
#define S1 10
#define S2 12
#define S3 11
#define sensorOut A0

int margin = 0;
int R, G, B;

// ================= QUEUES =================
const int MAX_QUEUE = 3;

int blueQueue[MAX_QUEUE] = {0,0,0};
int greenQueue[MAX_QUEUE] = {0,0,0};
int redQueue[MAX_QUEUE] = {0,0,0};

int blueCount = 0;
int greenCount = 0;
int redCount = 0;

bool objectAtSensor = false;

// ================= READ COLOR FAST =================
int readColorFast() {
  return pulseIn(sensorOut, LOW, 10000);
}

// ================= IMPROVED COLOR DETECTION =================
int detectColorOnce() {
  int redCountTmp = 0;
  int greenCountTmp = 0;
  int blueCountTmp = 0;

  for (int i = 0; i < 10; i++) {
    digitalWrite(S2, LOW);
    digitalWrite(S3, LOW);
    R = readColorFast();

    digitalWrite(S2, HIGH);
    digitalWrite(S3, HIGH);
    G = readColorFast();

    digitalWrite(S2, LOW);
    digitalWrite(S3, HIGH);
    B = readColorFast();

    if (R + margin < G && R + margin < B)
      redCountTmp++;
    else if (G + margin < R && G + margin < B)
      greenCountTmp++;
    else if (B + margin < R && B + margin < G)
      blueCountTmp++;

    delay(5);
  }

  if (blueCountTmp >= redCountTmp && blueCountTmp >= greenCountTmp)
    return 3;
  else if (greenCountTmp >= redCountTmp && greenCountTmp >= blueCountTmp)
    return 2;
  else
    return 1;
}

// ================= PRINT QUEUES =================
void printQueues() {
  Serial.print("BLUE Queue: ");
  for(int i=0;i<MAX_QUEUE;i++){
    Serial.print(blueQueue[i]==0?"EMPTY ":"BLUE ");
  }
  Serial.print(" | GREEN Queue: ");
  for(int i=0;i<MAX_QUEUE;i++){
    Serial.print(greenQueue[i]==0?"EMPTY ":"GREEN ");
  }
  Serial.print(" | RED Queue: ");
  for(int i=0;i<MAX_QUEUE;i++){
    Serial.print(redQueue[i]==0?"EMPTY ":"RED ");
  }
  Serial.println();
}

// ================= SERVO MOVE =================
void moveServo(Servo &s) {
  s.write(RIGHT);
  delay(SERVO_TIME);
  s.write(STOP);
  delay(700);
  s.write(LEFT);
  delay(SERVO_TIME);
  s.write(STOP);
}

// ================= SETUP =================
void setup() {
  Serial.begin(9600);

  blueServo.attach(6);
  greenServo.attach(7);
  redServo.attach(8);

  blueServo.write(STOP);
  greenServo.write(STOP);
  redServo.write(STOP);

  pinMode(INA, OUTPUT);
  pinMode(INB, OUTPUT);
  pinMode(ENA, OUTPUT);

  pinMode(IR_COLOR, INPUT);
  pinMode(IR_BLUE, INPUT);
  pinMode(IR_GREEN, INPUT);
  pinMode(IR_RED, INPUT);

  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
  pinMode(sensorOut, INPUT);

  digitalWrite(S0, HIGH);
  digitalWrite(S1, LOW);

  motorForward();
}

// ================= LOOP =================
void loop() {

  // ===== COLOR SENSOR AREA =====
  if (digitalRead(IR_COLOR) == LOW && objectAtSensor == false) {

    objectAtSensor = true;
   delay(100);
    motorStop();
    delay(500);

    int color = detectColorOnce();
    Serial.print("Detected Color: ");
    Serial.println(color==1?"RED":color==2?"GREEN":"BLUE");

    // Add to respective queue
    if(color==3 && blueCount<MAX_QUEUE){ blueQueue[blueCount]=3; blueCount++; }
    else if(color==2 && greenCount<MAX_QUEUE){ greenQueue[greenCount]=2; greenCount++; }
    else if(color==1 && redCount<MAX_QUEUE){ redQueue[redCount]=1; redCount++; }

    printQueues();
    motorForward();
  }

  if(digitalRead(IR_COLOR)==HIGH) objectAtSensor=false;

  // ===== BLUE GATE =====
  if(digitalRead(IR_BLUE)==LOW && blueCount>0){
    moveServo(blueServo);
    // shift queue
    for(int i=0;i<MAX_QUEUE-1;i++) blueQueue[i]=blueQueue[i+1];
    blueQueue[MAX_QUEUE-1]=0;
    blueCount--;
    Serial.println("BLUE Gate Activated");
    printQueues();
    delay(200);
  }

  // ===== GREEN GATE =====
  if(digitalRead(IR_GREEN)==LOW && greenCount>0){
    moveServo(greenServo);
    for(int i=0;i<MAX_QUEUE-1;i++) greenQueue[i]=greenQueue[i+1];
    greenQueue[MAX_QUEUE-1]=0;
    greenCount--;
    Serial.println("GREEN Gate Activated");
    printQueues();
    delay(200);
  }

  // ===== RED GATE =====
  if(digitalRead(IR_RED)==LOW && redCount>0){
    moveServo(redServo);
    for(int i=0;i<MAX_QUEUE-1;i++) redQueue[i]=redQueue[i+1];
    redQueue[MAX_QUEUE-1]=0;
    redCount--;
    Serial.println("RED Gate Activated");
    printQueues();
    delay(200);
  }

}

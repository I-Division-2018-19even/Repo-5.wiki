## PROGRAM
int motor1_ena = 2;

int motor1_in1 = 3;

int motor1_in2 = 4;



void setup() 

{ 

  Serial.begin(9600);

   pinMode( motor1_ena ,OUTPUT);
   pinMode( motor1_in1 , OUTPUT);
   pinMode( motor1_in2 , OUTPUT);
  
   pinMode(11,OUTPUT) ;  
   pinMode(12,OUTPUT) ;
   
  }

void loop()
{

  char c=Serial.read();

  if(c=='1')
 
 { 

    digitalWrite( motor1_in1, HIGH);
    digitalWrite( motor1_in2, LOW );
    analogWrite( motor1_ena , 100);  

  }
  else if (c=='0')
  {

    digitalWrite( motor1_in1, LOW);
    digitalWrite( motor1_in2, LOW );

  } 
  else if(c=='2')
  { 

    digitalWrite( motor1_in1,HIGH);
    digitalWrite( motor1_in2,LOW );
    analogWrite( motor1_ena,40); 

  }
  else if(c=='3')
  {
    
    digitalWrite( motor1_in1,HIGH);
    digitalWrite( motor1_in2,LOW );
    analogWrite( motor1_ena,60); 

  }
  else if(c=='4')
  {
    
    digitalWrite( motor1_in1,HIGH);
    digitalWrite( motor1_in2,LOW );
    analogWrite( motor1_ena,80); 

  }
  else if(c=='5')
  {
    
    digitalWrite( motor1_in1,HIGH);
    digitalWrite( motor1_in2,LOW );
    analogWrite( motor1_ena, 100); 
  }
  if(d=='6')
  {
    
    digitalWrite(11,HIGH);
    digitalWrite(12,LOW);
    delay(1000);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    
  }
  if(d=='7')
  {
    
    digitalWrite(11,LOW) ;
    digitalWrite(12,LOW);
  }
  }
  
## BUILT SUBSYSTEM PHOTO

# SUBSYSTEM 3 - APP UNIT
## FABRICATION PLAN

Part|Off the shelf/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximation time needed for fabrication
-|-|-|-|-
bluetooth module|off the shelf|electronics| | |

## INTERACTION ASPECT DETAILS
 ||Sub system 1|Sub system 2
-|-|-
Energy interaction|0|1
Data interaction|0|1
Material interaction|0|0
Spatial interaction|0|0
Explanation:||for the energy interaction we have app controlling the connections that are joined with arduino and relay module and bluetooth.

For the data interaction the signals from the app are transmitted to the subsystem 2 and we get the working of the project.




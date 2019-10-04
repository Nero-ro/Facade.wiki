## Класс Tuner

### Класс  Tuner содержит следующие значения и указатели:
* amplifer

### Класс  Tuner содержит следующие методы:
* on()
* off()
* setAm()
* setFm()
* setFrequency
* toString()

### Полный код Класса Tuner (.h): 
--------------------------------------------------------------------------------------------------------------------------
> #ifndef TUNER_H

> #define TUNER_H

> #include <QString>

> #include <iostream>

> #include "amplifier.h"

> using namespace std;

> class Tuner

> {

> private:

>     QString description;
>     Amplifier *amplifier;
>     double frequency;

> public:

>     Tuner(QString description, Amplifier *amplifier);
>     void on();
>     void off();
>     void setFrequency(double frequency);
>     void setAm();
>     void setFm();
>     QString toString();

> };

> #endif // TUNER_H

--------------------------------------------------------------------------------------------------------------------------

### 2 Часть (.cpp): 
--------------------------------------------------------------------------------------------------------------------------
> #include "tuner.h"

> Tuner::Tuner(QString description, Amplifier *amplifier)

> {
>     this->description = description;
> }

> void Tuner::on() {

>     cout << description.toStdString() << " on" << endl;
> }

> void Tuner::off() {

>     cout << description.toStdString() << " off" << endl;
> }

> void Tuner::setFrequency(double frequency) {

>     cout << description.toStdString() << " setting frequency to " << frequency << endl;
>     this->frequency = frequency;
> }

> void Tuner::setAm() {

>     cout << description.toStdString() << " setting AM mode" << endl;
> }

> void Tuner::setFm() {

>     cout << description.toStdString() << " setting FM mode" <<endl;
> }

> QString Tuner::toString() {

>     return description;
> }

--------------------------------------------------------------------------------------------------------------------------
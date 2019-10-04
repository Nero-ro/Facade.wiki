## Класс DvdPlayer

### Класс  DvdPlayer содержит следующие значения и указатели:
* amplifer

### Класс  DvdPlayer содержит следующие методы:
* on()
* off()
* eject()
* pause()
* play()
* play()
* setSurroundAudio()
* setTwoChannelAudio()
* stop()

### Полный код Класса DvdPlayer (.h): 
--------------------------------------------------------------------------------------------------------------------------
> #ifndef DVDPLAYER_H

> #define DVDPLAYER_H

> #include <QString>

> #include <iostream>

> #include "amplifier.h"

> using namespace std;

> class DvdPlayer

> {

> private:

>     QString description;
>     int currentTrack;
>     Amplifier *amplifier;
>     QString movie;

> public:

>     DvdPlayer(QString description, Amplifier *amplifier);
>     void on();
>     void off();
>     void eject();
>     void play(QString movie);
>     void play(int track);
>     void stop();
>     void pause();
>     void setTwoChannelAudio();
>     void setSurroundAudio();
>     QString toString();

> };

> #endif // DVDPLAYER_H


--------------------------------------------------------------------------------------------------------------------------
### 2 Часть (.cpp): 
--------------------------------------------------------------------------------------------------------------------------
> #include "dvdplayer.h"

> DvdPlayer::DvdPlayer(QString description, Amplifier *amplifier)

> {
>     this->description = description;
>     this->amplifier = amplifier;
> }

> void DvdPlayer::on() {

>     cout << description.toStdString() << " on" << endl;
> }

> void DvdPlayer::off() {

>     cout << description.toStdString() << " off" << endl;
> }

> void DvdPlayer::eject() {

>     movie = nullptr;
>     cout << description.toStdString() << " eject" << endl;
> }

> void DvdPlayer::play(QString movie) {

>     this->movie = movie;
>     currentTrack = 0;
>     cout << description.toStdString() << " playing \"" << movie.toStdString() << "\"" << endl;
> }

> void DvdPlayer::play(int track) {

>     if (movie == nullptr) {
>         cout << description.toStdString() << " can't play track " + track << " no dvd inserted" << endl;
>     }
>     else {
>         currentTrack = track;
>         cout << description.toStdString() << " playing track " + currentTrack << " of \"" + movie.toStdString() << "\"" << endl;
>     }
> }

> void DvdPlayer::stop() {

>     currentTrack = 0;
>     cout << description.toStdString() << " stopped \"" + movie.toStdString() << "\"" << endl;
> }

> void DvdPlayer::pause() {

>     cout << description.toStdString() << " paused \"" + movie.toStdString() << "\"" << endl;
> }

> void DvdPlayer::setTwoChannelAudio() {

>     cout << description.toStdString() << " set two channel audio" << endl;
> }

> void DvdPlayer::setSurroundAudio() {

>     cout << description.toStdString() << " set surround audio" << endl;
> }

> QString DvdPlayer::toString() {

>     return description;
> }

--------------------------------------------------------------------------------------------------------------------------
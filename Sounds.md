
If you want to add sound to your game I recommend downloading the fixed version of the Sound Sample [here](https://github.com/Zal0/GBSoundDemo)

![scr1](https://github.com/Zal0/GBSoundDemo/blob/master/screenshots/bgb00011.png?raw=true) ![scr2](https://github.com/Zal0/GBSoundDemo/blob/master/screenshots/bgb00012.png?raw=true) ![scr3](https://github.com/Zal0/GBSoundDemo/blob/master/screenshots/bgb00013.png?raw=true) ![scr4](https://github.com/Zal0/GBSoundDemo/blob/master/screenshots/bgb00014.png?raw=true) ![scr5](https://github.com/Zal0/GBSoundDemo/blob/master/screenshots/bgb00015.png?raw=true)

Pressing A + select will output the current register values, then you just need to call PlayFx with the values you see there. 

If you don't have music on your game then you need to init register 5 (take a look [here](http://gbdev.gg8.se/wiki/articles/Sound_tutorial)). Usually adding the next lines at the end of your method Start_STATE_GAME in StateGame.c will work for you
```C
void START() {
	...
	
	NR52_REG = 0x80; //Enables sound, you should always setup this first
	NR51_REG = 0xFF; //Enables all channels (left and right)
	NR50_REG = 0x77; //Max volume
}
```

You can add this sound when the enemy changes its direction on **SpriteEnemy.c**
```C
#include "Sound.h"
...
void UPDATE() {
	CUSTOM_DATA* data = (CUSTOM_DATA*)THIS->custom_data;
	if(TranslateSprite(THIS, 0, data->vy)) {
		data->vy = -data->vy;
		PlayFx(CHANNEL_4, 4, 0x0c, 0x41, 0x30, 0xc0);
	}
}
```
and this one when an enemy kills the player on **SpritePlayer.c**
```C
#include "Sound.h"
...
void Update_SpritePlayer() {
	...
	SPRITEMANAGER_ITERATE(i, spr) {
		if(spr->type == SpriteEnemy) {
			if(CheckCollision(THIS, spr)) {
				PlayFx(CHANNEL_1, 10, 0x4f, 0xc7, 0xf3, 0x73, 0x86);
				SetState(StateGame);
			}
		}
	}
	...
}
```
don't forget to include **Sound.h** in both files

If you are playing an fx at the same time the music is playing and the music is using that channel then you need to mute it for a moment (the second parameter in PlayFx is the number of frames you want that music channel to be muted)
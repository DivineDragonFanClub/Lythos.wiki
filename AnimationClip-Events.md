| Event name | Localized name | Float | Int | String | Uses an object? |
|--|--|--|--|--|--|
| 攻撃可能範囲 | Attack range (Area where attack is possible) | -5 | -35000 | 
| 前キャンセル | Cancel (what comes) before
| 魔法動作1 | Magic Action 1 |
| 魔法動作1 | Magic Action 2 |
| 魔法動作3 | Magic Action 3 |
| 表情 | Facial Expression || 1 (for Angry) | Name of the animation (Angry) |
| 音攻撃ボイス | Sound Attack Voice | || Name of the audio event (V_Attack_L) |
| 後キャン始 | After cancel start
| 後キャン終 | After cancel end
| 羽ばたき | Wing Flap | 1 |
| 手綱 | Reins | 0 | 1/0 | つかむ (Grab)/離す (Release) | No
| 相手動作 | Opponent's behavior | 0 | 1 | Name of the animation (Ready) |
| ワールド時間 | World Time | 0.7 (ratio) | 3 |
| Vec3 | Vector3 | Value | 2 | ルート移動後 (After Run Movement?)/命中方向 (In the direction of the target)/命中位置 (Strike Location) |
| 重い動作始 | Initiate heavy action/Start of heavy action | 
| 重い動作終 | End heavy action/End of heavy action |
| 素早い動作始 | Initiate quick action/Start of quick action |
| 素早い動作終 | End quick action/End of quick action |
| 武器アニメ | Weapon Animation | 0 | 1 | Close |
| 音汎用 | General Purpose Audio (SFX?) | 0 | 0 | UnitMaterial/WingFlap/CriticalUp/SE_Critical_Drg0AM_Sw1_01 |
| 注目率 | Unk | 8 | 80 | 
| 汎用Object | General Purpose Object? | 0 | 0 | PC |
| カメラ | Camera | 0 | 3 | Camera name (VCam_Selfie, ...) |
| カメラ戻す | Restore Camera |
| パーティクル | Particles | 0 | 2 | Name of bone (c_trans) |
| 地面パーティクル | Ground Particles | 1.466667 | 0
| ジャンプ | Jump | 1.05 | 65152 |
| 左足上昇 |
| 右足上昇 |
| 武器軌跡終 | End of Weapon Trail |
| 相手回避 | Avoid Opponent? |
| 武器軌跡始 | Start Tracking Weapon |
| 命中 | Hit | | 294972 | 右手で斬る (Use Right Hand to Strike) |
| 着地 | Landing | -1.5 |

## 表情 (Expression)
Play a facial expression for the character.

### Notes
While all of the game's `表情 (Expression)` events have both a `string` and an `int` parameter, it seems (from reading the code and through experimentation) that only the `string` is actually used. 

The `int` happens to correspond to the index of the corresponding position of the `string` in the `AC_Face` `AnimatorController`'s list of facial animation clips. The animation editor provides a dropdown of known facial expressions to use taking from this list.

## 音攻撃ボイス (Sound attack voice)
Play the character's attack voice clip (string)

The `int` value is usually `0`, but for most Engage attack animations, the value is `1`. This could be used as a flag for something but needs to be investigated.

### Known values for string
`V_Attack_H`, `V_Attack_H_RoyEngage`, `V_Attack_L`, `V_Engage_Attack`.

### Notes
The game takes the string as the event, and sets a switch for the name of the character. If the string provided is `V_Attack_L`, the resulting Wwise event is `V_Attack_L` with a person switch `Misutira`, `V_Attack_L`, switch `Marth`, `V_Attack_L`, switch `ENEMY_F2`, etc.

## 音必殺ボイス (Critical attack voice)
Plays the character's critical attack voice clip.

Unlike the normal attack voice clip, this doesn't need a string parameter.

It does take an int parameter of unknown purpose, but all of the game's events of this type use an int parameter of `1`.

## 音汎用 (Generic sound)

Plays the sound clip specified in the string parameter.

Also takes an int parameter with an unknown purpose.

## 命中 (Hit)
Tell the game an attack connected.

The int is a packed value that needs to be decoded.
The string value seems to be superfluous and describes in Japanese the type of hit.

### Actual parameters (packed in the int)

Use the editor to set this values.

1. Hitstop Scale
`One, Half, Quarter, Zero`. This tells the game how long to freeze the animation when a hit is made

2. Slash Type
`Slash, Sting, Blow, Undisplay, Magic`. Plays associated sound effect and particles.

3. Slash Direction
Represented as a normalized Vec3. For Slash at least, this is the glowy line that shows after the attack.

4. Hit Hand Type
An int. TBD.

5. Is Dummy
If true, not the "actual" attack. For example, the swordmaster critical animation makes three stabbing actions that the enemy responds to, but two of them are `Is Dummy`.

## 武器アニメ (Weapon animation)

Plays an animation on the character's equipped weapon.

### Notes
While all of the game's `武器アニメ (Weapon animation)` events have both a `string` and an `int` parameter, it seems (from reading the code and through experimentation) that only the `string` is actually used. 

Here are the string/int combinations found in the game's events:
```
"Open", 0
"Close", 1
"OpenHold", 2
"OpenLoop", 3
```

## 汎用Object (Generic Object)

While the name of the function implies that it would be used for various purposes, in reality, it is only ever used to provide a reference `PrefetchedCurve_Bridge` object, with `PC` as the string parameter.

### Explanation
This lets the game preload the `PrefetchedCurve_Bridge` object, which is used for weapon trails.

## 武器軌跡始 (Weapon trail start)

This requires the existence of a `汎用Object (Generic Object)` with the proper setup.

This starts the weapon trail. It takes both a float and int parameter with, at this time, unknown effects.

A single animation clip can have multiple start and end events.

## 武器軌跡終 (Weapon trail end)

Ends a weapon trail that was started by 武器軌跡始 (Weapon trail start). 


## 相手回避 (Opponent dodge)
Defines when the opponent would start dodge this particular attack, if the attack misses.

## 相手動作 (Opponent action)
Plays an animation on the opponent.
In the game's events this is only ever called with the string parameter `Ready`. 

## Vec3
This is actually a family of events that serve different purposes for the game.


## 重い動作始 | 重い動作終 (Start/end of heavy motion), 素早い動作始 | 素早い動作終 (Start/end of fast motion)

These events always come in a start/end pair. Their function is unclear, but heavy motion/light movement motion speed is set in
`Combat.CharacterGameStatus$$ImportImpl	71027e0c80`


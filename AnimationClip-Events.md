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

# 表情 (Expression)
Play a facial expression for the character.

## Notes
While all of the game's `表情 (Expression)` events have both a `string` and an `int` parameter, it seems (from reading the code and in practice) that only the `string` is actually used. The `int` happens to correspond to the index of the corresponding position of the `string` in the `AC_Face` `AnimatorController`'s list of facial animation clips. The animation editor provides a dropdown of known facial expressions to use taking from this list.

# 音攻撃ボイス (Sound Attack Voice)
Play the character's attack voice clip.

The int provided is used to determine which side says the line.

## Known values for string
`V_Attack_H`, `V_Attack_H_RoyEngage`, `V_Attack_L`, `V_Engage_Attack`.

## Notes
The game takes the string and adds on the name of the character. If the string provided is `V_Attack_L`, the resulting Wwise event emitted looks like `V_Attack_L_Misutira`, `V_Attack_L_Marth`, `V_Attack_L_ENEMY_F2`, etc.




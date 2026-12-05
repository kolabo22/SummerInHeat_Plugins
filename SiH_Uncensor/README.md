# SiH_Uncensor - Extended Features & Texture Templates / 追加機能・テンプレート案内

## Added Features / 追加機能について

Added the following features to `SiH_Uncensor`:
* **Body, Tongue, and Lip texture replacement** (`BD00_RGBA.png`, `FC_fcparts.png`, `FC_lip_RGB.png`).
* **Body gloss / specular reduction** with configurable strength (`0` to `100%`, disabled by default at `0%`).

`SiH_Uncensor` に以下の機能を追加いたしました：
* **Bodyテクスチャー・舌テクスチャー・口紅テクスチャーの差し替え機能**を実装しました。
* **肌のてかり（艶）抑え機能**を実装しました（初期値は `0%` で無効）。

---

## How Body Gloss Adjustment Works / 艶（光沢）の調整方法

* **Plugin Setting (`Body gloss reduction strength`)**: Controls the strength of the gloss reduction effect (`0` = OFF / vanilla behavior, `100` = full effect).
* **In-Game Slider (`Body Gloss` / 肌の光沢スライダー)**: Controls the actual amount of gloss on the skin (`0` = matte-leaning, `100` = high gloss).

* **プラグイン側（`Body gloss reduction strength`）**＝「艶を抑える機能の強さ（`0`＝機能OFF・バニラ挙動、`100`＝機能フル稼働）」
* **ゲーム側（`肌の光沢スライダー`）**＝「肌そのものの艶の量（`0`＝マット寄り、`100`＝艶々）」

---

## Custom Texture Replacement (`replacements` folder) / テクスチャ差し替え一覧

Place renamed `.png` files into `BepInEx\plugins\SiH_Uncensor\replacements\` to apply them in-game:

| Target Filename | Resolution | Target Part / Slot | Notes |
| :--- | :--- | :--- | :--- |
| `BD00_RGBA.png` | 2048x2048 | Body (`_ColorLayer`) | Use a bright white base (RGB ~245–255) so in-game skin color and suntan settings work properly. |
| `FC_fcparts.png` | 512x512 | Tongue (`_MainTex`) | Applies to Tongue A and Tongue B (`FC_Tongue` material). |
| `FC_lip_RGB.png` | 512x512 | Lip (`_MainTex`) | Works together with the in-game lip color palette. |

> **Templates & Samples**: Safe base templates, UV wireframes, and sample textures (`BD00_RGBA`, `FC_fcparts`, `FC_lip_RGB`) are included in this folder (`SiH_Uncensor`).

---

## Additional Textures & Mods / 外部配布テクスチャ・MOD案内

For realistic versions of `PenisPussy.png` and `sectional.png`, as well as other mods, please check the "Other 3D Eroge Uploader" (その他の3D(エロ)ゲーム関連うぷろだ) at:
* `h〇〇p://uppervolta-3d.net/`

`PenisPussy.png` と `sectional.png` のリアルバージョンやその他のMODは、`h〇〇p://uppervolta-3d.net/` の「その他の3D(エロ)ゲーム関連うぷろだ」に置いてありますのでそちらを参照してください。

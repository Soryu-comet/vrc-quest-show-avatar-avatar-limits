# VRChat Quest対応: "Show Avatar" 表示の実際の仕様について (2026年1月版)

**結論:**
ポリゴン数（`Triangles`）は**大幅に超過しても表示されます。**
ファイルサイズ（`Download Size` / `Uncompressed Size`）は**厳守しなくてはなりません。**

---

## 1. 許容される超過（Show Avatarで表示可能）
以下の項目は、公式リミットを超えても `Performance Rank` が **Very Poor** になるだけで、手動で「Show Avatar」を行えば表示されます。

| 項目 (Official Terms) | 公式ドキュメント (Poor上限) | 実際の挙動・許容ライン |
| :--- | :--- | :--- |
| **Triangles**<br>(ポリゴン数) | **20,000** 以下 | **制限なし (青天井)**<br>70,000でも100,000でも表示可能です。無理に20,000まで削る必要はありません。<br>※ただし重いとFPSは下がります。 |
| **Material Slots**<br>(マテリアル数) | **4** 以下 | **制限なし**<br>数個～十数個あっても表示されます。<br>※描画負荷（Draw Call）は増えます。 |
| **PhysBone Components**<br>(揺れもの設定数) | **8** 以下 | **制限なし (動作はする)**<br>※ただしクライアント側の `Performance Options` で制限されている場合、超過分は揺れなくなります。 |

---

## 2. 絶対要件（ハードリミット）
以下の項目は**超過・違反すると、アップロードが拒否されるか、ロードエラー（Avatar Security Checks Failed. など）になります。** 

| 項目 (Official Terms) | 絶対上限 (Hard Limit) | 対策・注意点 |
| :--- | :--- | :--- |
| **Download Size**<br>(圧縮パッケージサイズ) | **10 MB** 以下 | **【最重要】**<br>VRChatのサーバーからダウンロードする際のサイズ。これを超えるとロードされません。 |
| **Uncompressed Size**<br>(展開後のメモリサイズ) | **40 MB** 以下 | **【最重要】**<br>SDK 3.5以降の厳格なアップロード制限です。テクスチャ解像度が高いと一瞬で引っかかります。 |
| **Shader**<br>(シェーダー) | **VRChat Mobile系** 必須 | PC用の `Standard` や `LilToon` (PC設定のまま) 等は使用不可。<br>`VRChat/Mobile/Toon Lit` または `Toon Standard`を使用しなくてはなりません。|

---

## 3. 強制的に無効化される機能
表示自体は成功しても、Quest単騎環境ではシステム側で勝手に削除されるコンポーネントです。

* **Lights** (光源): 全て削除されます。アバター自体を発光させるギミックは機能しません。
* **Audio Sources** (音源): 基本的に再生されません（または強制ミュート）。
* **Constraints** (旧 Unity Constraints): 新しい `VRChat Constraints` に移行していない場合、正常に動作しません。
* **Post Processingなど**: 使用できません。

---

## 4. 要約

1.  **Shaderを変更する**: 必ずQuest対応シェーダーにする。
2.  **テクスチャ設定を詰める**:
    * これがファイルサイズ（`Download Size` / `Uncompressed Size`）削減の9割を占めます。
    * UnityのInspectorで `Max Size` を **1024** や **512** に下げる。
    * `Compression` を **ASTC** など高圧縮なものにする。

3.  **ポリゴン数はそのままで可**

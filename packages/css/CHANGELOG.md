# @giftee/abukuma-css

## 4.0.3

### Patch Changes

- [#1427](https://github.com/giftee/design-system/pull/1427) [`6b5468b`](https://github.com/giftee/design-system/commit/6b5468b5fb86782844f8261849a58b8bfb0fdb88) Thanks [@renovate](https://github.com/apps/renovate)! - 開発時依存の `cross-spawn` の override バージョンを v8 に更新（公開パッケージの実行時の挙動に変更なし）
- Updated dependencies [[`6b5468b`](https://github.com/giftee/design-system/commit/6b5468b5fb86782844f8261849a58b8bfb0fdb88)]:
  - @giftee/abukuma-design-tokens@4.0.3

## 4.0.2

### Patch Changes

- [#1410](https://github.com/giftee/design-system/pull/1410) [`41c949d`](https://github.com/giftee/design-system/commit/41c949def6e90c9d4a09f3b5729bd4e1b96f4623) Thanks [@egurinko](https://github.com/egurinko)! - 依存パッケージの脆弱性対応（Dependabot alert）として、`cross-spawn`・`ws` の override バージョンを更新
- Updated dependencies [[`41c949d`](https://github.com/giftee/design-system/commit/41c949def6e90c9d4a09f3b5729bd4e1b96f4623)]:
  - @giftee/abukuma-design-tokens@4.0.2

## 4.0.1

### Patch Changes

- [#1349](https://github.com/giftee/design-system/pull/1349) [`732bb0f`](https://github.com/giftee/design-system/commit/732bb0f1e32e129247bc660349b7b209477ad96b) Thanks [@egurinko](https://github.com/egurinko)! - 依存パッケージの脆弱性対応（Dependabot alert）として、`esbuild`・`glob`・`minimatch` の override バージョンを更新
- Updated dependencies [[`732bb0f`](https://github.com/giftee/design-system/commit/732bb0f1e32e129247bc660349b7b209477ad96b)]:
  - @giftee/abukuma-design-tokens@4.0.1

## 4.0.0

### Major Changes

- [#1326](https://github.com/giftee/design-system/pull/1326) [`ba55f36`](https://github.com/giftee/design-system/commit/ba55f36b8c348f4344ed906530f5508eb79ef9ec) Thanks [@egurinko](https://github.com/egurinko)! - [breaking]対応する Node.js のバージョンを >=20 に変更（Node.js 18 のサポートを終了）

### Patch Changes

- Updated dependencies [[`ba55f36`](https://github.com/giftee/design-system/commit/ba55f36b8c348f4344ed906530f5508eb79ef9ec)]:
  - @giftee/abukuma-design-tokens@4.0.0

## 3.5.0

### Minor Changes

- [#1290](https://github.com/giftee/design-system/pull/1290) [`cc8d64d`](https://github.com/giftee/design-system/commit/cc8d64d09b94d5fb4280868e8f83d875ca712e3f) Thanks [@takumi-gb](https://github.com/takumi-gb)! - [add:utility]active-background / focus-visible-background / focus-visible-outlineを追加

## 3.4.0

### Minor Changes

- [#1231](https://github.com/giftee/design-system/pull/1231) [`50ba842`](https://github.com/giftee/design-system/commit/50ba84213eb3626ccce95d2d1e88dc4bcb69d987) Thanks [@aidyak](https://github.com/aidyak)! - [add:utility]hover-backgroundを追加

## 3.3.1

### Patch Changes

- Updated dependencies [[`6ea6ec4`](https://github.com/giftee/design-system/commit/6ea6ec4864d52d3ac1b6f0f9fa0c6ef5fe3293aa), [`fe72c1d`](https://github.com/giftee/design-system/commit/fe72c1df0552c4da815f80b0bdd6917016d16295)]:
  - @giftee/abukuma-design-tokens@3.0.0

## 3.3.0

### Minor Changes

- [#1111](https://github.com/giftee/design-system/pull/1111) [`dc72a07`](https://github.com/giftee/design-system/commit/dc72a0708cba4294dde5a161f258c25da0cf89d0) Thanks [@aidyak](https://github.com/aidyak)! - [fix: Select] ドロップダウンの色をブランドカラーから灰色に変更

## 3.2.1

### Patch Changes

- [#1064](https://github.com/giftee/design-system/pull/1064) [`b26f1d4`](https://github.com/giftee/design-system/commit/b26f1d423293ebbc8f72aae5232517c76ccab634) Thanks [@aidyak](https://github.com/aidyak)! - [fix: Accordion] 開閉アイコンを黒色からブランドカラーに変更

## 3.2.0

### Minor Changes

- [#1007](https://github.com/giftee/design-system/pull/1007) [`93488c4`](https://github.com/giftee/design-system/commit/93488c4bff5da574b68576c0346d10271b5a7a42) Thanks [@egurinko](https://github.com/egurinko)! - [Change] Checkbox, Radio, Textfield, Select から is-disabled クラスを削除し、disabled attribute 利用に統一

## 3.1.9

### Patch Changes

- [#984](https://github.com/giftee/design-system/pull/984) [`519dde5`](https://github.com/giftee/design-system/commit/519dde55d842ff58d626cb1df81558aff7ae3b3c) Thanks [@egurinko](https://github.com/egurinko)! - [fix:Modal] モーダルの text color が UA 定義のものになっているので、デザインシステム定義の text color なるように修正

- [#987](https://github.com/giftee/design-system/pull/987) [`5dfebe8`](https://github.com/giftee/design-system/commit/5dfebe8bbddc83485b04d558769255ee1d86407b) Thanks [@egurinko](https://github.com/egurinko)! - [fix:Checkbox] Tab キーで Checkbox に focus 移動時に、focus 状態を視覚的に見えるようにする

- [#839](https://github.com/giftee/design-system/pull/839) [`effa23a`](https://github.com/giftee/design-system/commit/effa23a945b9a1eca8b82f182ff1d905f501813c) Thanks [@aoki-ryusei](https://github.com/aoki-ryusei)! - Storybook の popover で最低限 popover の動作をするようにする

## 3.1.8

### Patch Changes

- [#818](https://github.com/giftee/design-system/pull/818) [`853c360`](https://github.com/giftee/design-system/commit/853c36074355bb8e5f9bcbad1927fceacd3f65b1) Thanks [@egurinko](https://github.com/egurinko)! - [fix:Modal] top_layer をサポートしていない古いブラウザで、Modal が開けない問題を修正

## 3.1.7

### Patch Changes

- [#792](https://github.com/giftee/design-system/pull/792) [`e8e7b9f`](https://github.com/giftee/design-system/commit/e8e7b9fb257ca90c4ab8670719ddc12db0aa4d81) Thanks [@linus-vanpelt919](https://github.com/linus-vanpelt919)! - [fix:stepper] z-index を修正

## 3.1.6

### Patch Changes

- [#769](https://github.com/giftee/design-system/pull/769) [`7a4a196`](https://github.com/giftee/design-system/commit/7a4a196e594cffc03f97d9c0c77db6d9f5fb8ff0) Thanks [@egurinko](https://github.com/egurinko)! - [fix:Dropzone] エラー時の背景色を白から薄い赤に修正

## 3.1.5

### Patch Changes

- [#744](https://github.com/giftee/design-system/pull/744) [`a00f237`](https://github.com/giftee/design-system/commit/a00f237034802af4a02163f6621e4d7f957b5c45) Thanks [@aoki-ryusei](https://github.com/aoki-ryusei)! - [fix: statusLabel]–ab-semantic-color-text-defaul を–ab-semantic-color-text-default に修正

## 3.1.4

### Patch Changes

- [#705](https://github.com/giftee/design-system/pull/705) [`9f5370a`](https://github.com/giftee/design-system/commit/9f5370a448bb61ec4e6c25fa5defa1827903a8aa) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement:Checkbox] Focus 時に outline を導入し、視認性を向上

## 3.1.3

### Patch Changes

- [#622](https://github.com/giftee/design-system/pull/622) [`8019c9c`](https://github.com/giftee/design-system/commit/8019c9c23d704c4c247d42ef71fcc152e5c00a0b) Thanks [@linus-vanpelt919](https://github.com/linus-vanpelt919)! - [fix:modal] モーダル表示時に位置が先頭に戻る問題を修正

## 3.1.2

### Patch Changes

- [#621](https://github.com/giftee/design-system/pull/621) [`091e4b8`](https://github.com/giftee/design-system/commit/091e4b814bcef5c1399358f45403aa29ec5fb618) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [fix:Textfield] error かつ focus された時に、negative color の outline が出るように修正

## 3.1.1

### Patch Changes

- [#605](https://github.com/giftee/design-system/pull/605) [`65728ad`](https://github.com/giftee/design-system/commit/65728add2ed1ee0c0f07bef4f3b82c070ea4127d) Thanks [@egurinko](https://github.com/egurinko)! - [change] 視認性向上のために、focus 時に outline がつくように変更

- Updated dependencies [[`0a12780`](https://github.com/giftee/design-system/commit/0a1278037068ae3f9a3e39e39b75f87cc832a70f)]:
  - @giftee/abukuma-design-tokens@2.1.0

## 3.1.0

### Minor Changes

- [#602](https://github.com/giftee/design-system/pull/602) [`4e8b0dd`](https://github.com/giftee/design-system/commit/4e8b0dd2fa43a20459cdd5a7e3c4cbaa243652f2) Thanks [@egurinko](https://github.com/egurinko)! - [add:DateTimePicker] DateTimePicker コンポーネントを追加

### Patch Changes

- [#598](https://github.com/giftee/design-system/pull/598) [`213c429`](https://github.com/giftee/design-system/commit/213c429fb5be961f9778b37f2ad7a6975194b9e5) Thanks [@egurinko](https://github.com/egurinko)! - [Add:DatePicker] Date Picker コンポーネントを追加

## 3.0.8

### Patch Changes

- [#558](https://github.com/giftee/design-system/pull/558) [`c7928e0`](https://github.com/giftee/design-system/commit/c7928e0b0b89a4e8438eb355cda88ff1dfa4ad43) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [feature：component] Select へ disabled 属性のスタイルを追加

## 3.0.7

### Patch Changes

- [#555](https://github.com/giftee/design-system/pull/555) [`c6404a9`](https://github.com/giftee/design-system/commit/c6404a91ad929d75cbe3dcd007d73c4d1939e62f) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [fix:Select] input value が長い時に 3 点リーダーで省略しつつアイコンに重ならないようにする

## 3.0.6

### Patch Changes

- [#539](https://github.com/giftee/design-system/pull/539) [`9d5cc78`](https://github.com/giftee/design-system/commit/9d5cc788ad9865f609f7389bbc72a9ea11b3d556) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [feature：component] Textfield へ disabled 属性のスタイルを追加

- [#541](https://github.com/giftee/design-system/pull/541) [`40c461c`](https://github.com/giftee/design-system/commit/40c461ca7a01f70313a74c5f67e9c218a0b810b2) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [enhancement:fieldset] Fieldset コンポーネントに disabled 状態を追加

- [#528](https://github.com/giftee/design-system/pull/528) [`970beac`](https://github.com/giftee/design-system/commit/970beacd4eb1d7dae8f55f182d834edceb9d656a) Thanks [@yacchi1123](https://github.com/yacchi1123)! - [feature：component] Checkbox へ disabled 属性のスタイルを追加

- [#538](https://github.com/giftee/design-system/pull/538) [`ef5579e`](https://github.com/giftee/design-system/commit/ef5579e068706ec911baf6d6136193723a55b5fd) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [feature：component] Radio へ disabled 属性のスタイルを追加

## 3.0.5

### Patch Changes

- [#501](https://github.com/giftee/design-system/pull/501) [`fba7aee`](https://github.com/giftee/design-system/commit/fba7aeea85282f3b5b663a7318a16f55658e65de) Thanks [@egurinko](https://github.com/egurinko)! - [change:Textfield/Select] label と input の margin を 16px から 8px に変更

## 3.0.4

### Patch Changes

- [#359](https://github.com/giftee/design-system/pull/359) [`a81a931`](https://github.com/giftee/design-system/commit/a81a931d1b17363999eff88828ca5a5393bb208e) Thanks [@yacchi1123](https://github.com/yacchi1123)! - [add:Fieldset] Fieldset を追加

- [#449](https://github.com/giftee/design-system/pull/449) [`d1a90c7`](https://github.com/giftee/design-system/commit/d1a90c7ad67e939411c8546cbb423950621abed2) Thanks [@yacchi1123](https://github.com/yacchi1123)! - [add:Stepper] Stepper を追加

- [#489](https://github.com/giftee/design-system/pull/489) [`a901dae`](https://github.com/giftee/design-system/commit/a901dae2129acd4ae78e7d0d1ca2a30f1bebfade) Thanks [@ishikawamitsugi](https://github.com/ishikawamitsugi)! - [feature:utility] spacing (margin/padding) にレスポンシブ対応を追加

## 3.0.3

### Patch Changes

- [#468](https://github.com/giftee/design-system/pull/468) [`933da09`](https://github.com/giftee/design-system/commit/933da09f2b8692fe2a891c1c9bfb578058589f28) Thanks [@egurinko](https://github.com/egurinko)! - [fix:Typography] Typography の Type が効かなくなっていたので修正

- Updated dependencies [[`80ea686`](https://github.com/giftee/design-system/commit/80ea686a2a5c9f42427ca59858c600c7c842a357)]:
  - @giftee/abukuma-design-tokens@2.0.3

## 3.0.2

### Patch Changes

- Updated dependencies [[`938bef4`](https://github.com/giftee/design-system/commit/938bef42ffd075e366ccbc58becba523a504cf14)]:
  - @giftee/abukuma-design-tokens@2.0.2

## 3.0.1

### Patch Changes

- Updated dependencies [[`62603f9`](https://github.com/giftee/design-system/commit/62603f966fd6717ca77b6913638ef0013d1cd8f0), [`238f2ea`](https://github.com/giftee/design-system/commit/238f2eaf66761e6b3719bb4cb9a16838171aafbf)]:
  - @giftee/abukuma-design-tokens@2.0.1

## 3.0.0

### Major Changes

- [#460](https://github.com/giftee/design-system/pull/460) [`8b847c6`](https://github.com/giftee/design-system/commit/8b847c61066cd59611a02c53e5785786f9586c60) Thanks [@egurinko](https://github.com/egurinko)! - [breaking] g4b テーマを marine にリネームし、coral-light を追加

### Patch Changes

- Updated dependencies [[`07ca443`](https://github.com/giftee/design-system/commit/07ca443f11d8fdbb683e995fa69ea003dd592dfd), [`daa3620`](https://github.com/giftee/design-system/commit/daa3620d3914f1c8ab62ecaf0d0964fc778fe4bc), [`630f410`](https://github.com/giftee/design-system/commit/630f410de7c6d12d84b31d299b353e4de61692b3)]:
  - @giftee/abukuma-design-tokens@2.0.0

## 2.0.1

### Patch Changes

- [#429](https://github.com/giftee/design-system/pull/429) [`be899e8`](https://github.com/giftee/design-system/commit/be899e83171f814f403539800cc86b3fa410b5c0) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [breaking: Select] エラー表示に helptext ではなく error-message クラスを利用する

## 2.0.0

### Major Changes

- [#406](https://github.com/giftee/design-system/pull/406) [`09307b4`](https://github.com/giftee/design-system/commit/09307b4531bbbf10e773c0b9903ae3278f4d5da7) Thanks [@egurinko](https://github.com/egurinko)! - [breaking: Textfield] エラー表示には helptext ではなく error-message クラスを使う

## 1.1.2

### Patch Changes

- [#376](https://github.com/giftee/design-system/pull/376) [`98d230b`](https://github.com/giftee/design-system/commit/98d230b15fcd4e7a32f2ca9facfce7c6bb397b41) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement] @import の deprecation warning に対応

- Updated dependencies [[`8727de5`](https://github.com/giftee/design-system/commit/8727de5481cf8182863406e665f8745243dced6c), [`7962ed2`](https://github.com/giftee/design-system/commit/7962ed28709cfaea8108c7f0ca51380f354bba68)]:
  - @giftee/abukuma-design-tokens@1.0.1

## 1.1.1

### Patch Changes

- [#366](https://github.com/giftee/design-system/pull/366) [`f875add`](https://github.com/giftee/design-system/commit/f875addd331a4bfc003a45c90d0c1c5762b18622) Thanks [@devin-ai-integration](https://github.com/apps/devin-ai-integration)! - [enhancement] vite を v6 に upgrade

- [#360](https://github.com/giftee/design-system/pull/360) [`e0cf236`](https://github.com/giftee/design-system/commit/e0cf2368255363f927fa9b098fc9f1f868df4561) Thanks [@egurinko](https://github.com/egurinko)! - [fix:InlineAlert] 親要素が centering すると inline-alert も centering される問題を修正

## 1.1.0

### Minor Changes

- [#227](https://github.com/giftee/design-system/pull/227) [`33dacb7`](https://github.com/giftee/design-system/commit/33dacb7090e533a96c309a6088e9d45457f52f63) Thanks [@egurinko](https://github.com/egurinko)! - [add:IconButton] negative color を追加

## 1.0.2

### Patch Changes

- [#220](https://github.com/giftee/design-system/pull/220) [`123f7c3`](https://github.com/giftee/design-system/commit/123f7c30523061cfdb59de41a16cb9add0a65ed4) Thanks [@Usk0930](https://github.com/Usk0930)! - [fix:GridTable] 端の cell に rowspan が設定されている時、隣の cell の padding が 2 行目以降でずれてしまう問題を修正

## 1.0.1

### Patch Changes

- [#204](https://github.com/giftee/design-system/pull/204) [`3d3928b`](https://github.com/giftee/design-system/commit/3d3928bf1d4102ca36bdb7b05365a42eca28636b) Thanks [@egurinko](https://github.com/egurinko)! - [enhance:Menu]ネストした MenuItem の左 padding が狭い問題を修正

- [#203](https://github.com/giftee/design-system/pull/203) [`b5593a5`](https://github.com/giftee/design-system/commit/b5593a5b8b53b2ee456441c125eb593632fbb76d) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement:Accordion] boreder-radius を設定し丸い印象に変更

## 1.0.0

### Major Changes

- [#196](https://github.com/giftee/design-system/pull/196) [`3e60770`](https://github.com/giftee/design-system/commit/3e60770fd691c0cba7ce7c19a27be67624f02d23) Thanks [@egurinko](https://github.com/egurinko)! - [breaking-change: Menu] Menu のスタイルを新しい Abukuma に合わせました

### Patch Changes

- Updated dependencies [[`c900704`](https://github.com/giftee/design-system/commit/c900704b838af6abcc8a8fe6c843326dc4f5c19b)]:
  - @giftee/abukuma-design-tokens@1.0.0

## 0.1.16

### Patch Changes

- Updated dependencies [[`931370e`](https://github.com/giftee/design-system/commit/931370edfc2a3fa3708b6a860d26712ed60e5ef9)]:
  - @giftee/abukuma-design-tokens@0.1.6

## 0.1.15

### Patch Changes

- [#142](https://github.com/giftee/design-system/pull/142) [`684de8d`](https://github.com/giftee/design-system/commit/684de8dcac499fab1b782c0f20136f11d30984c4) Thanks [@egurinko](https://github.com/egurinko)! - [change:LinkText] Focus 時は underline なしにした

- [#145](https://github.com/giftee/design-system/pull/145) [`6026690`](https://github.com/giftee/design-system/commit/6026690c7a3f904d65bcaeee882aa7ddd81cb5d4) Thanks [@egurinko](https://github.com/egurinko)! - [add:LinkText] optional で underline なしの LinkText を追加

## 0.1.14

### Patch Changes

- [#132](https://github.com/giftee/design-system/pull/132) [`00087dc`](https://github.com/giftee/design-system/commit/00087dccd83d62da233be714aaeb4d9e3e3c9275) Thanks [@egurinko](https://github.com/egurinko)! - [fix:GridTable] align right, left をすると head と body のセルが揃わない問題を修正

- [#130](https://github.com/giftee/design-system/pull/130) [`042d4ba`](https://github.com/giftee/design-system/commit/042d4ba1a5738768f18211e0762c5309b9f3d180) Thanks [@egurinko](https://github.com/egurinko)! - [change:Gridtable] クラス名を Gridtable から GridTable に変更

## 0.1.13

### Patch Changes

- [#122](https://github.com/giftee/design-system/pull/122) [`8389b5c`](https://github.com/giftee/design-system/commit/8389b5c02c2a32b879928e12f13f548550bf7106) Thanks [@egurinko](https://github.com/egurinko)! - [change:Select] option は OS 標準を利用するように変更

## 0.1.12

### Patch Changes

- [#119](https://github.com/giftee/design-system/pull/119) [`f43678f`](https://github.com/giftee/design-system/commit/f43678fa9b36797810b496f5c5432ecbdcf14949) Thanks [@egurinko](https://github.com/egurinko)! - [change:Textfield] textarea 利用時に rows, cols 指定を可能とした

- Updated dependencies [[`c234e43`](https://github.com/giftee/design-system/commit/c234e43b900592f3e684d43cb3f8b041952bcea2)]:
  - @giftee/abukuma-design-tokens@0.1.5

## 0.1.11

### Patch Changes

- [#81](https://github.com/giftee/design-system/pull/81) [`00a33ab`](https://github.com/giftee/design-system/commit/00a33ab02cd5f4a5253fbe92572ff4c6b5036515) Thanks [@conayw](https://github.com/conayw)! - [add:Gridtable] Gridtable を追加

## 0.1.10

### Patch Changes

- [#76](https://github.com/giftee/design-system/pull/76) [`3ba3586`](https://github.com/giftee/design-system/commit/3ba3586cb71b05f7dc173bbd2db56efb52a69d3a) Thanks [@r-matsuura](https://github.com/r-matsuura)! - [fix:table]1 セルのみ表示するとき、左側の border-radius が適用されない問題の修正

## 0.1.9

### Patch Changes

- Updated dependencies [[`b6bad3b`](https://github.com/giftee/design-system/commit/b6bad3b592f489a1199c13da7bcaa510e0909994)]:
  - @giftee/abukuma-design-tokens@0.1.4

## 0.1.8

### Patch Changes

- [#35](https://github.com/giftee/design-system/pull/35) [`48dac6c`](https://github.com/giftee/design-system/commit/48dac6c7db69eab31e83a98fbdb50eca8b854139) Thanks [@egurinko](https://github.com/egurinko)! - [add:border-radius] border-radius に方向指定ができるようにした

## 0.1.7

### Patch Changes

- [#32](https://github.com/giftee/design-system/pull/32) [`b555a68`](https://github.com/giftee/design-system/commit/b555a680cc3c81db8a64969cbe856e20fdcd7de2) Thanks [@egurinko](https://github.com/egurinko)! - [breaking change: Divider] size をなくし 1px のみにする

## 0.1.6

### Patch Changes

- Updated dependencies [[`fa12615`](https://github.com/giftee/design-system/commit/fa12615ed178b000295dd270b1713df1d3a86980)]:
  - @giftee/abukuma-design-tokens@0.1.3

## 0.1.5

### Patch Changes

- [#26](https://github.com/giftee/design-system/pull/26) [`92740f7`](https://github.com/giftee/design-system/commit/92740f76f90d6ceeb26ae87cf7b419d965c156ee) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement:LinkText] LinkText が block 要素にならないように display: flex を inline-flex に変更

## 0.1.4

### Patch Changes

- [#24](https://github.com/giftee/design-system/pull/24) [`eb12084`](https://github.com/giftee/design-system/commit/eb12084c54c9221a34b1f061e075f0f505d36d52) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement] Tab のデザインを v1 に変更

## 0.1.3

### Patch Changes

- [#22](https://github.com/giftee/design-system/pull/22) [`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b) Thanks [@egurinko](https://github.com/egurinko)! - [breaking change] IconButton の negative を neutral に rename

- [#22](https://github.com/giftee/design-system/pull/22) [`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b) Thanks [@egurinko](https://github.com/egurinko)! - [breaking change] Button の negative を negative color に変更し、旧 negative デザインは neutral に改名

- [#22](https://github.com/giftee/design-system/pull/22) [`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b) Thanks [@egurinko](https://github.com/egurinko)! - [change] Table の見た目を新しい見た目に変更

- Updated dependencies [[`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b), [`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b)]:
  - @giftee/abukuma-design-tokens@0.1.2

## 0.1.2

### Patch Changes

- [#9](https://github.com/giftee/design-system/pull/9) [`7420262`](https://github.com/giftee/design-system/commit/74202623aff9ee0f349f11b895c3570fc910e8f2) Thanks [@egurinko](https://github.com/egurinko)! - [change] Modal の bg-color に bg-base を付与

- [#11](https://github.com/giftee/design-system/pull/11) [`9d948bf`](https://github.com/giftee/design-system/commit/9d948bff6bdee49fc0d0ab6e36001c1f10355425) Thanks [@egurinko](https://github.com/egurinko)! - [remove] Snackbar を削除

- [#7](https://github.com/giftee/design-system/pull/7) [`e179102`](https://github.com/giftee/design-system/commit/e179102e096ebcb56acff748a012a5df1506b02e) Thanks [@egurinko](https://github.com/egurinko)! - [add] LinkText に Icon を付与可能にした

- [#6](https://github.com/giftee/design-system/pull/6) [`a46b326`](https://github.com/giftee/design-system/commit/a46b3265b1a108a704981e6cd73a7de23fed2917) Thanks [@egurinko](https://github.com/egurinko)! - [chore] InlineAlert の border-radius を 8px から 16px に変更

- [#10](https://github.com/giftee/design-system/pull/10) [`4573dbc`](https://github.com/giftee/design-system/commit/4573dbcde9e0b749871038c051074d0d36a2eea1) Thanks [@egurinko](https://github.com/egurinko)! - [chore] Popover の box-shadow を変更

## 0.1.1

### Patch Changes

- [#2](https://github.com/giftee/design-system/pull/2) [`fd5ad52`](https://github.com/giftee/design-system/commit/fd5ad52b49ed85ca65e86ace67815721d586e615) Thanks [@egurinko](https://github.com/egurinko)! - [changed] background color から base-primary, base-secondary, base-accent を削除

- Updated dependencies [[`2ca57b5`](https://github.com/giftee/design-system/commit/2ca57b5a155df7e16200fb7fc710030775bb5f43)]:
  - @giftee/abukuma-design-tokens@0.1.1

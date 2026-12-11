# @giftee/abukuma-design-tokens

## 4.0.3

### Patch Changes

- [#1427](https://github.com/giftee/design-system/pull/1427) [`6b5468b`](https://github.com/giftee/design-system/commit/6b5468b5fb86782844f8261849a58b8bfb0fdb88) Thanks [@renovate](https://github.com/apps/renovate)! - 開発時依存の `cross-spawn` の override バージョンを v8 に更新（公開パッケージの実行時の挙動に変更なし）

## 4.0.2

### Patch Changes

- [#1410](https://github.com/giftee/design-system/pull/1410) [`41c949d`](https://github.com/giftee/design-system/commit/41c949def6e90c9d4a09f3b5729bd4e1b96f4623) Thanks [@egurinko](https://github.com/egurinko)! - 依存パッケージの脆弱性対応（Dependabot alert）として、`cross-spawn`・`ws` の override バージョンを更新

## 4.0.1

### Patch Changes

- [#1349](https://github.com/giftee/design-system/pull/1349) [`732bb0f`](https://github.com/giftee/design-system/commit/732bb0f1e32e129247bc660349b7b209477ad96b) Thanks [@egurinko](https://github.com/egurinko)! - 依存パッケージの脆弱性対応（Dependabot alert）として、`esbuild`・`glob`・`minimatch` の override バージョンを更新

## 4.0.0

### Major Changes

- [#1326](https://github.com/giftee/design-system/pull/1326) [`ba55f36`](https://github.com/giftee/design-system/commit/ba55f36b8c348f4344ed906530f5508eb79ef9ec) Thanks [@egurinko](https://github.com/egurinko)! - [breaking]対応する Node.js のバージョンを >=20 に変更（Node.js 18 のサポートを終了）

## 3.0.0

### Major Changes

- [#1160](https://github.com/giftee/design-system/pull/1160) [`6ea6ec4`](https://github.com/giftee/design-system/commit/6ea6ec4864d52d3ac1b6f0f9fa0c6ef5fe3293aa) Thanks [@aidyak](https://github.com/aidyak)! - [add:theme]skeleton-dark を追加

### Patch Changes

- [#1158](https://github.com/giftee/design-system/pull/1158) [`fe72c1d`](https://github.com/giftee/design-system/commit/fe72c1df0552c4da815f80b0bdd6917016d16295) Thanks [@aidyak](https://github.com/aidyak)! - [fix: format] Figma export プラグイン変更に合わせてデザイントークンを W3C Design Tokens 形式に移行

## 2.1.0

### Minor Changes

- [#604](https://github.com/giftee/design-system/pull/604) [`0a12780`](https://github.com/giftee/design-system/commit/0a1278037068ae3f9a3e39e39b75f87cc832a70f) Thanks [@egurinko](https://github.com/egurinko)! - [change] ブランドカラーで contain されている場合、hover,active,focus の時に色が薄くなるのではなく濃くなるようにした

## 2.0.3

### Patch Changes

- [`80ea686`](https://github.com/giftee/design-system/commit/80ea686a2a5c9f42427ca59858c600c7c842a357) Thanks [@egurinko](https://github.com/egurinko)! - [fix] esm で import するときに、default をつけないといけない問題を修正

## 2.0.2

### Patch Changes

- [#465](https://github.com/giftee/design-system/pull/465) [`938bef4`](https://github.com/giftee/design-system/commit/938bef42ffd075e366ccbc58becba523a504cf14) Thanks [@egurinko](https://github.com/egurinko)! - [fix] JavaScript の import がうまく出来ない問題を修正

## 2.0.1

### Patch Changes

- [#464](https://github.com/giftee/design-system/pull/464) [`62603f9`](https://github.com/giftee/design-system/commit/62603f966fd6717ca77b6913638ef0013d1cd8f0) Thanks [@egurinko](https://github.com/egurinko)! - [fix] StyleDictionary update でトークンがうまく CSS に吐き出せてない問題を修正

- [#462](https://github.com/giftee/design-system/pull/462) [`238f2ea`](https://github.com/giftee/design-system/commit/238f2eaf66761e6b3719bb4cb9a16838171aafbf) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement] DesignToken を esm で build できるようにする

## 2.0.0

### Major Changes

- [#458](https://github.com/giftee/design-system/pull/458) [`07ca443`](https://github.com/giftee/design-system/commit/07ca443f11d8fdbb683e995fa69ea003dd592dfd) Thanks [@egurinko](https://github.com/egurinko)! - [add] coral-light のデザイントークンを追加し、新テーマとして扱えるようにする

- [#456](https://github.com/giftee/design-system/pull/456) [`630f410`](https://github.com/giftee/design-system/commit/630f410de7c6d12d84b31d299b353e4de61692b3) Thanks [@egurinko](https://github.com/egurinko)! - [breaking] g4b-light, g4b-dark を marine-light, marine-dark にリネーム

### Patch Changes

- [#459](https://github.com/giftee/design-system/pull/459) [`daa3620`](https://github.com/giftee/design-system/commit/daa3620d3914f1c8ab62ecaf0d0964fc778fe4bc) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement] primitive color の追加と利用してない token の削除

## 1.0.1

### Patch Changes

- [#379](https://github.com/giftee/design-system/pull/379) [`8727de5`](https://github.com/giftee/design-system/commit/8727de5481cf8182863406e665f8745243dced6c) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement] sass の @import の deprecation warning に対応

- [#381](https://github.com/giftee/design-system/pull/381) [`7962ed2`](https://github.com/giftee/design-system/commit/7962ed28709cfaea8108c7f0ca51380f354bba68) Thanks [@egurinko](https://github.com/egurinko)! - [enhancement] type: module にして、デフォルトを esm で扱えるようにする

## 1.0.0

### Major Changes

- [#199](https://github.com/giftee/design-system/pull/199) [`c900704`](https://github.com/giftee/design-system/commit/c900704b838af6abcc8a8fe6c843326dc4f5c19b) Thanks [@egurinko](https://github.com/egurinko)! - [chore]デザイントークンの並び替え

## 0.1.6

### Patch Changes

- [#194](https://github.com/giftee/design-system/pull/194) [`931370e`](https://github.com/giftee/design-system/commit/931370edfc2a3fa3708b6a860d26712ed60e5ef9) Thanks [@egurinko](https://github.com/egurinko)! - [change:light-bg-color] bg-rest-secondary と border color が薄くなった

## 0.1.5

### Patch Changes

- [#118](https://github.com/giftee/design-system/pull/118) [`c234e43`](https://github.com/giftee/design-system/commit/c234e43b900592f3e684d43cb3f8b041952bcea2) Thanks [@egurinko](https://github.com/egurinko)! - [change:red] g4b-dark テーマ時の視認性を上げるために red を微調整

## 0.1.4

### Patch Changes

- [#65](https://github.com/giftee/design-system/pull/65) [`b6bad3b`](https://github.com/giftee/design-system/commit/b6bad3b592f489a1199c13da7bcaa510e0909994) Thanks [@egurinko](https://github.com/egurinko)! - [add:theme] g4b-dark を theme に追加

## 0.1.3

### Patch Changes

- [#30](https://github.com/giftee/design-system/pull/30) [`fa12615`](https://github.com/giftee/design-system/commit/fa12615ed178b000295dd270b1713df1d3a86980) Thanks [@egurinko](https://github.com/egurinko)! - [fix:font-weight] font-weight: 400 のデザイントークンを regular から 400 に修正

## 0.1.2

### Patch Changes

- [#22](https://github.com/giftee/design-system/pull/22) [`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b) Thanks [@egurinko](https://github.com/egurinko)! - [add] hover,focus,pressed on negative を追加

- [#22](https://github.com/giftee/design-system/pull/22) [`40ddc07`](https://github.com/giftee/design-system/commit/40ddc0773da814af28bc5b437b60a99041e18f9b) Thanks [@egurinko](https://github.com/egurinko)! - [change] background color の rest-secondary の color を slate.100 から steel.100 にする

## 0.1.1

### Patch Changes

- [#1](https://github.com/giftee/design-system/pull/1) [`2ca57b5`](https://github.com/giftee/design-system/commit/2ca57b5a155df7e16200fb7fc710030775bb5f43) Thanks [@egurinko](https://github.com/egurinko)! - [change] background-color に base を追加し、base-primary, base-secondary, base-accent を削除
